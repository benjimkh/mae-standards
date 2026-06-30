# OBA Phase 0 — Research

**Status:** Complete  
**Purpose:** Deep architectural study of existing frameworks before any design decision is made.  
**Method:** For each topic: what problem does it solve, what is reusable, what OBA should adopt, what OBA should reject, and why.

---

## Foreword: The Danger of Borrowing

Every framework in this study was designed to solve a specific problem in a specific era for a specific kind of organization. TOGAF was designed for large government and military IT programs. Knowledge graphs were designed for search engines and encyclopedias. MCP was designed for LLM tool use. None of them were designed for an AI-native organizational brain that must serve any industry for decades.

The goal of this research is not to find the framework OBA should adopt. It is to find the **timeless principles** that survive context, strip the rest, and build something new on what remains.

Every adoption decision below is followed by a rejection. Every principle extracted is accompanied by why the source framework's specific expression of it is inadequate.

---

## I. Enterprise Architecture

### TOGAF (The Open Group Architecture Framework)

**Problem it solves:** Large organizations trying to align IT systems with business strategy found that engineers designed systems without understanding business goals, and business leaders made strategy without understanding technical constraints. TOGAF provides a common language and process (the Architecture Development Method — ADM) to bridge them.

**Core ideas:**
- Four architecture domains: Business, Data, Application, Technology
- The Architecture Development Method (ADM): iterative cycle from architecture vision through implementation governance
- Building Blocks: modular, reusable architectural components
- Architecture Repository: centralized store of architectural assets
- Stakeholder views: different stakeholders (CEO, architect, developer) need different views of the same architecture

**What OBA adopts:**
- **Stakeholder views as a first-class concept.** A CEO needs a different view of organizational knowledge than a data engineer or a new employee. The OBA Knowledge Model must support view generation, not just document storage.
- **The Architecture Repository concept.** Every architectural decision is an asset. OBA's Brain is the Architecture Repository for organizational knowledge.
- **Building Blocks.** Reusable knowledge patterns (decision records, postmortems, sprint retrospectives) are OBA's building blocks.
- **Iterative governance cycles.** The quarterly review in CAOS has the right shape. OBA formalizes this into a governing cycle with defined inputs, outputs, and artefacts.

**What OBA rejects:**
- **The phase-gate process.** TOGAF's ADM has 9 phases with formal deliverables at each gate. This is designed for multi-year waterfall IT programs. OBA must support continuous evolution, not periodic project deliveries.
- **The complexity of the meta-model.** TOGAF's full meta-model has hundreds of entity types. OBA's knowledge model must be learnable in a day.
- **Organization-as-IT-program assumption.** TOGAF treats the organization as something that IT programs serve. OBA treats knowledge as the organization's primary asset — IT is just one of many knowledge sources.

**Timeless principle extracted:** *Different observers need different views of the same underlying reality. Good architecture separates the underlying model from how it is presented to each observer.*

---

### Zachman Framework

**Problem it solves:** Different people ask different questions about any complex system: What (data)? How (function)? When (time)? Who (people)? Where (network)? Why (motivation)? And they ask these questions at different levels of abstraction: executive concept, business owner's model, architect's design, engineer's specification, technician's implementation. Zachman provides a 6×6 matrix that classifies all possible questions about any complex system.

**Core ideas:**
- The framework is a classification schema, not a process
- Every cell in the matrix (question × abstraction level) represents a distinct perspective
- The combination of question and abstraction level defines a primitive, irreducible perspective
- No cell is more important than another; completeness requires all cells

**What OBA adopts:**
- **The orthogonal question set.** "What, How, When, Who, Where, Why" is a powerful completeness heuristic. Any knowledge object can be described along all six dimensions. OBA's knowledge model should ensure no dimension is missing.
- **Abstraction levels as a first-class concept.** The same organizational fact (e.g., "we have a subscription product") exists at the executive level (revenue model), the architect level (service design), and the operational level (database schema). OBA must track which abstraction level a knowledge claim addresses.

**What OBA rejects:**
- **The 6×6 rigidity.** Real organizational knowledge does not fit neatly into 36 cells. The matrix imposes a classification burden without delivering automation or intelligence.
- **The process-free nature.** Zachman describes what to document, not how to govern it, evolve it, or search it. A classification schema without lifecycle management becomes a museum.

**Timeless principle extracted:** *Knowledge about any complex system spans multiple dimensions and multiple abstraction levels. Completeness requires explicit coverage of all dimensions, not just the ones the author finds natural.*

---

### ArchiMate

**Problem it solves:** Enterprise architects needed a language for modeling relationships between business processes, application components, and technology infrastructure — and visualizing how they interact. ArchiMate provides a rich, typed relationship vocabulary.

**Core ideas:**
- Three layers: Business, Application, Technology
- Typed relationships: Serving (provides functionality to), Realization (implements or concretizes), Assignment (responsibility), Aggregation (part of), Composition (mandatory part of), Triggering (causes), Flow (transfers)
- Cross-layer connectives: how business processes are realized by applications running on technology

**What OBA adopts:**
- **Typed relationships as a fundamental design decision.** CAOS v1's `related` field is an untyped list. This is inadequate for any serious knowledge graph. OBA must require typed relationships (CITES, SUPERSEDES, CONTRADICTS, REALIZES, DEPENDS_ON, INFORMS, ANSWERS). Untyped relationships cannot be traversed with purpose.
- **Cross-layer connectives.** A strategic decision (business layer) realizes a technology choice (technology layer). OBA must model these cross-layer dependencies explicitly.

**What OBA rejects:**
- **The visualization-first orientation.** ArchiMate was designed to produce diagrams. OBA stores knowledge as data; diagrams are generated views, not the primary artifact.
- **The static snapshot model.** ArchiMate models describe architecture at a point in time. OBA requires temporal knowledge that tracks how relationships evolve.

**Timeless principle extracted:** *Relationships between knowledge objects are as important as the objects themselves. Every relationship must have a type, and that type determines what inferences can be made.*

---

## II. Knowledge Management

### Knowledge Graphs

**Problem it solves:** Isolated documents cannot answer questions that span multiple documents. If you know "Alice manages Team A" and "Team A owns Service B" and "Service B was involved in Incident C," connecting these facts requires graph traversal, not text search. Knowledge graphs make entities and relationships first-class.

**Core ideas:**
- Nodes are entities (Person, Team, Service, Incident, Decision)
- Edges are typed relationships (manages, owns, caused, resolved)
- Properties on both nodes and edges
- Traversal enables multi-hop reasoning: "Which people are responsible for services that have experienced incidents in Q2?"
- Graph schemas (ontologies) define what entities and relationships are valid

**What OBA adopts:**
- **The entity-first mental model.** OBA's primary unit of knowledge is not the document — it is the entity. Documents are containers for claims about entities. The graph connects these claims.
- **Typed relationships.** Already established via ArchiMate. Knowledge graphs provide the implementation model.
- **Multi-hop traversal.** An AI agent that can traverse the knowledge graph can answer questions that no single document can answer.
- **Schema/ontology enforcement.** OBA must define a core ontology: what entity types exist, what relationship types exist, what properties each requires.

**What OBA rejects:**
- **RDF/OWL complexity.** The W3C semantic web stack (RDF, OWL, SPARQL) was designed for public web-scale data integration. Its complexity is unnecessary for organizational knowledge. OBA should use a simplified property graph model.
- **The closed-world assumption of some graph databases.** In an organizational context, absence of a fact does not mean the fact is false — it may simply mean it hasn't been captured yet.

**Timeless principle extracted:** *Organizational knowledge is fundamentally relational. Any system that stores documents without modeling the relationships between the entities those documents describe is storing facts without understanding.*

---

### Metadata Governance

**Problem it solves:** As data and knowledge assets proliferate, their value degrades without consistent descriptions. "What is this field?" "Who owns it?" "Is this still valid?" Metadata governance defines who is responsible for what descriptive information, and enforces that the descriptions are accurate, complete, and current.

**Core ideas:**
- Metadata as a first-class asset (not an afterthought)
- Business glossary: canonical definitions of terms
- Data stewardship: named humans responsible for specific knowledge domains
- Lineage: tracking where knowledge came from and how it was transformed
- Quality dimensions: completeness, accuracy, consistency, timeliness, uniqueness

**What OBA adopts:**
- **Domain stewardship (plural, not singular).** CAOS v1 has one KB Steward for the entire Brain. This breaks at scale. OBA must support domain-level stewards — each knowledge domain has a named owner responsible for its health.
- **The business glossary concept.** OBA must maintain a canonical entity registry: the authoritative definition of every significant entity type in the organization (Person, Team, Product, Project, Metric, Decision).
- **Quality dimensions as explicit health metrics.** CAOS v1 has good health metrics but they are brain-wide. OBA should track quality per domain and per entity type.
- **Lineage as a requirement.** Every knowledge claim in OBA must carry a provenance chain — not just who wrote it, but what evidence it is based on.

**What OBA rejects:**
- **Metadata governance as a separate process from knowledge creation.** Traditional MDM treats metadata governance as an administrative layer on top of data assets. In OBA, metadata is embedded in every document at creation time — it is not added later.

**Timeless principle extracted:** *Metadata is not documentation — it is governance. Every knowledge object without accurate, complete, current metadata is ungovernable.*

---

### Master Data Management (MDM)

**Problem it solves:** Large organizations have multiple systems that each maintain their own copy of the same entity — Customer in CRM, Customer in billing, Customer in support. These copies diverge. MDM defines the "golden record" — the single authoritative instance of each core entity.

**Core ideas:**
- Master entities: Person, Organization, Product, Location (domain-specific variants exist)
- Golden record: the reconciled, authoritative version of an entity across all systems
- Entity resolution: determining when two records from different systems refer to the same real-world entity
- Hub and spoke architecture: master data hub serves as source of truth for all subscribing systems
- Survivorship rules: when two records conflict, which field value survives?

**What OBA adopts:**
- **The golden record concept.** Every entity in OBA has exactly one authoritative representation — its canonical profile. All other documents reference this canonical entity by ID, never by duplicate definition.
- **Entity resolution.** When an agent captures "the CEO said X," OBA must resolve "CEO" to the specific Person entity with the appropriate time-bound authority. Ambiguous entity references are a knowledge quality defect.
- **Survivorship rules.** When two knowledge claims about the same entity conflict, OBA needs explicit precedence rules (Authority Model) to determine which survives. CAOS v1 has a 5-level authority hierarchy — this is the right shape but needs formal survivorship logic.

**What OBA rejects:**
- **The hub-and-spoke integration architecture.** MDM was designed for integrating enterprise IT systems. OBA is not integrating databases — it is capturing knowledge. The integration concern is real but secondary to the knowledge model.
- **The data quality-first orientation.** MDM focuses on clean, duplicate-free data. OBA must handle the reality that organizational knowledge is often uncertain, contradictory, and incomplete. Perfect golden records are not always achievable.

**Timeless principle extracted:** *Every significant entity in an organization should have exactly one authoritative representation. All other references point to it, never duplicate it.*

---

### Data Lineage and Provenance

**Problem it solves:** When an analysis produces a number — "customer retention dropped 12% in Q3" — and a decision is made based on that number, and the number turns out to be wrong, the organization needs to trace backward: where did the number come from? What transformations was it subjected to? Who signed off on the methodology? Without lineage, erroneous knowledge cannot be corrected at the root.

**Core ideas:**
- Lineage: the path a piece of data took from source to current form
- Provenance: the metadata about the origin and custodianship of a knowledge claim
- Transformation tracking: each step that modified the data is recorded
- Impact analysis: which downstream claims would be invalidated if this upstream source is wrong?

**What OBA adopts:**
- **Provenance as a required field on every knowledge claim.** Not an optional annotation. Every claim has: `source`, `source_type` (direct_observation | secondary_report | inference | assumption), `extraction_date`, `confidence`, and `evidence_refs`.
- **Impact chain analysis.** When a knowledge claim is flagged as disputed or corrected, OBA must identify all downstream claims that derived from it and flag them for review.
- **The lineage graph as a separate structure from the knowledge graph.** The knowledge graph answers "what is true?" The lineage graph answers "why do we believe it?" Both are necessary.

**What OBA rejects:**
- **Automated pipeline lineage tools (dbt, OpenLineage).** These are designed for data transformation pipelines, not for organizational knowledge claims. OBA needs a simplified provenance model appropriate for human and AI-authored content.

**Timeless principle extracted:** *Every knowledge claim must carry its origin story. Without provenance, the system cannot distinguish a fact from a guess, a current truth from an outdated one, a verified observation from an inherited assumption.*

---

### Taxonomy and Ontology

**Problem it solves:** Taxonomy organizes concepts into hierarchical classifications (is-a relationships). Ontology defines the full semantic model — entities, properties, relationships, axioms. Both solve the problem of ambiguity: "what does this term mean?" and "how does this concept relate to others?"

**Core ideas:**
- Taxonomy: hierarchical tree (e.g., Content Type → Movie → Drama → Crime Drama)
- Ontology: network of concepts with typed relationships, properties, and axioms
- Controlled vocabulary: a defined, limited set of approved terms
- Faceted classification: multiple parallel taxonomies (by type, by audience, by region, by status)

**What OBA adopts:**
- **A controlled vocabulary for every domain.** Every industry instantiation of OBA must define its canonical terms as part of onboarding. This prevents the proliferation of synonyms ("team" vs "squad" vs "group") that fragment search and analysis.
- **A core OBA ontology.** The universal OBA schema defines: Person, Team, Product, Project, Decision, Incident, Meeting, Knowledge Claim, Agent. All industry extensions inherit from this core.
- **Faceted classification.** Documents have multiple classification dimensions simultaneously: document type, knowledge tier, domain, entity, temporal scope. No single hierarchy is adequate.

**What OBA rejects:**
- **Deep ontological formalism.** OWL and Description Logics enable automated reasoning but require expert maintenance. OBA's ontology must be maintained by domain stewards, not ontology engineers.
- **Universal ontologies (DBpedia, Schema.org).** These are designed for public knowledge. Organizational knowledge requires private, domain-specific vocabularies that may conflict with public conventions.

**Timeless principle extracted:** *Shared vocabulary is a prerequisite for shared understanding. Any system that allows multiple terms for the same concept, or uses the same term for multiple concepts, is not a knowledge system — it is a noise generator.*

---

## III. AI Systems

### Multi-Agent Systems

**Problem it solves:** Single agents become bottlenecks, accumulate too much context, and fail when specialized knowledge is needed across multiple domains simultaneously. Multi-agent systems distribute cognitive labor across specialized agents that coordinate to accomplish goals beyond any single agent's capability.

**Core ideas:**
- Specialization: each agent has a bounded domain and capability set
- Coordination protocols: how agents communicate, hand off tasks, and resolve conflicts
- Blackboard architecture: shared workspace (the Brain) where agents post and read findings
- Contract nets: agents bid on tasks they are capable of handling
- Emergent intelligence: the collective achieves more than the sum of parts

**What OBA adopts:**
- **The blackboard model as the primary coordination mechanism.** Agents coordinate through the Brain, not through direct messages. An agent writes findings; another agent reads them later. This is loosely coupled, temporally decoupled, and auditable.
- **Strict capability boundaries.** CAOS v1's "one agent, one domain" is exactly right. OBA formalizes this into a Capability Registry: a structured declaration of what each agent can read, write, execute, and decide.
- **Formal handoff protocols.** When an agent encounters a task outside its domain, it does not attempt it — it creates a follow-up action with the correct target agent and context. The handoff is a knowledge object, not a private message.

**What OBA rejects:**
- **Tight coupling between agents.** Agent-to-agent direct messaging creates hidden state, untraceable reasoning, and coordination bottlenecks. All coordination must flow through the Brain.
- **Emergent organization.** MAS literature discusses agents that self-organize. OBA requires human-governed organization. Agents operate within defined boundaries; humans draw those boundaries.

**Timeless principle extracted:** *Intelligence is distributed. Coordination must be explicit, traceable, and mediated through a shared state that survives any individual agent.*

---

### Agent Memory Architecture

**Problem it solves:** LLM agents by default have no persistent memory between sessions. Every conversation starts from zero. For organizational knowledge management, this means agents cannot learn, cannot remember commitments, cannot build on prior work.

**Core ideas:**
- Semantic memory: factual knowledge about the world ("Redis is the caching layer")
- Episodic memory: autobiographical records of past events ("On 2026-06-15 we discussed the payment gateway migration")
- Procedural memory: how to do things ("Here is how to create a decision record")
- Working memory: the current context window
- Three storage strategies: in-context (current window), external retrieval (brain search), parametric (model weights)

**What OBA adopts:**
- **The three-memory-type model as the design target.** CAOS v1 only implements semantic memory explicitly. OBA formalizes all three:
  - Semantic → Knowledge objects in the Brain (entities, claims, relationships)
  - Episodic → Meeting summaries, decision records, incident postmortems (already in CAOS, but not named as episodic)
  - Procedural → Agent skills, SOUL.md, operational playbooks
- **The separation of storage strategies.** Not all knowledge belongs in the context window. Not all knowledge belongs in the Brain. The routing logic is: working memory → context window; recent and relevant → retrieved via RAG; permanent → commited to Brain.

**What OBA rejects:**
- **Parametric memory as a knowledge store.** Baking organizational knowledge into model weights (fine-tuning) is expensive, slow, and creates knowledge that cannot be governed, versioned, or disputed. All organizational knowledge must be external and governed.

**Timeless principle extracted:** *Human organizations have three types of memory. AI agents serving organizations must implement all three, with distinct storage mechanisms and governance rules for each.*

---

### RAG (Retrieval-Augmented Generation)

**Problem it solves:** LLM knowledge is frozen at training time and lacks organizational context. Providing all organizational knowledge in the context window is impossible at scale. RAG retrieves relevant knowledge fragments just-in-time, augmenting the model's generation with current, specific organizational context.

**Core ideas:**
- Indexing: documents are chunked and embedded into vector representations
- Retrieval: user query is embedded; nearest-neighbor search finds relevant chunks
- Augmentation: retrieved chunks are prepended to the prompt
- Hybrid retrieval: combine dense (vector) search with sparse (keyword) search for best results
- Re-ranking: a second model re-ranks retrieved results for relevance

**What OBA adopts:**
- **Hybrid search as the standard retrieval mechanism.** CAOS v1's ripgrep-only approach works at small scale (< 500 documents). At scale, OBA needs both keyword search (for exact entity/concept matches) and semantic search (for conceptually similar but differently worded content).
- **Chunk design as a knowledge architecture decision.** How you chunk documents determines what can be retrieved. OBA documents should be structured to produce meaningful retrieval units — frontmatter + one section, not the full document.
- **RAG as the agent context engineering mechanism.** Before any agent answers a question, it retrieves the relevant knowledge from the Brain. This is the formalized version of CAOS's "read before write" principle.

**What OBA rejects:**
- **RAG as a substitute for knowledge governance.** RAG retrieves the most relevant content — but if the Brain contains outdated, conflicting, or low-quality content, RAG faithfully retrieves garbage. The quality of retrieved knowledge is bounded by the quality of the Brain. Knowledge governance is not optional just because retrieval is automatic.
- **Pure vector search.** Vector similarity finds semantically related content but misses exact entity matches. "What is the current status of Project X?" requires retrieving documents about Project X specifically, not just semantically similar projects. Hybrid search is required.

**Timeless principle extracted:** *Intelligence is bounded by the quality of its retrieval. A smart agent with a corrupt knowledge base produces confidently wrong answers. Knowledge governance and retrieval quality are inseparable.*

---

### Tool Governance and MCP

**Problem it solves:** As agents gain access to more tools (databases, APIs, file systems), the surface area for errors, security breaches, and unintended consequences grows. Without governance, agents call tools with incorrect parameters, access data they should not, and take irreversible actions without confirmation.

**Core ideas:**
- Tool registry: a catalog of available tools with their contracts (inputs, outputs, side effects)
- Capability declaration: each agent declares which tools it may use
- Principle of least privilege: agents get only the tools they need for their declared responsibilities
- Reversibility classification: tools are classified as read-only, reversible, or irreversible
- MCP (Model Context Protocol): a standard protocol for LLMs to discover and call tools

**What OBA adopts:**
- **A formal Tool Registry as part of OBA's governance model.** Every tool available to any agent is declared in the registry with: name, capability class, side effect profile (read-only/reversible/irreversible), authorization level required, rate limits.
- **Reversibility as a first-class safety classification.** Before an agent calls any tool, it must know whether the action can be undone. Irreversible tools require higher authorization than reversible ones.
- **MCP as the standard tool protocol for OBA.** OBA agents communicate with external systems via MCP, not custom integrations. This provides a stable, governable interface regardless of which underlying tools change.

**What OBA rejects:**
- **Tool proliferation without governance.** Adding tools to agents because they "might be useful" creates ungovernable systems. Every tool must be justified by a specific capability it enables that no existing tool provides.

**Timeless principle extracted:** *Every capability an agent possesses is a potential for both value and harm. Capability governance is not a constraint on agents — it is the mechanism by which human organizations maintain authority over their AI systems.*

---

### Context Engineering

**Problem it solves:** The context window is finite. Everything an agent knows in a given moment must fit in it. Poor context engineering — putting too much, too little, or the wrong things in context — is the most common cause of agent failures.

**Core ideas:**
- Context window as the agent's working memory
- Selective retrieval: load only what is needed for the current task
- Context compression: summarize long prior histories rather than including them verbatim
- Persona management: the agent's identity and operating principles are the most important context
- Context pollution: irrelevant content degrades performance even if context space is available

**What OBA adopts:**
- **SOUL.md size limits as a context engineering constraint.** CAOS v1's 1,200-token SOUL.md limit is exactly right. OBA formalizes this: agent identity context is the most expensive allocation because it is always present. It must be dense and exact.
- **Dynamic context assembly.** Before every agent action, the context is assembled from: agent identity (SOUL.md) + task-relevant knowledge (retrieved from Brain) + conversation state. These three components have defined size budgets.
- **Context as a resource to be allocated, not a container to be filled.** Every token in the context window has a cost. Context engineering is the discipline of maximizing relevance per token.

**What OBA rejects:**
- **Static context.** Giving an agent a fixed system prompt that includes "everything it might ever need" is poor engineering. The knowledge context must be dynamically assembled based on the specific task.

**Timeless principle extracted:** *Attention is finite. Architecture must decide, in advance, what an agent will know at the moment of action. This decision is as important as the agent's model choice.*

---

## IV. Organizational Theory

### Conway's Law

**Problem it solves:** Organizations repeatedly discover that their systems end up mirroring their communication structure — not by design, but because the people who communicate most freely build the most integrated interfaces between their systems. Conway's Law makes this visible so it can be managed.

**Core ideas:**
- "Any organization that designs a system will produce a design whose structure is a copy of the organization's communication structure."
- Team topologies determine system architecture
- Deliberate organizational design can shape system design (the "reverse Conway maneuver")

**What OBA adopts:**
- **The organization's knowledge structure will mirror its communication structure.** OBA's Brain structure should NOT mirror the org chart — it should mirror the actual knowledge flow. If QA knows more about backend behavior than the backend team documents, QA should be a knowledge producer for backend documentation.
- **The reverse Conway maneuver for knowledge architecture.** By deliberately designing OBA's knowledge domains, organizations can shape how knowledge flows. The Brain's structure is a lever for organizational design.

**What OBA rejects:**
- **Conway's Law as fate.** The insight is that existing organizations will unconsciously reproduce their structure. OBA uses this insight as a design principle, not as a deterministic constraint.

**Timeless principle extracted:** *A knowledge system that ignores the organization's actual communication patterns will be adopted by nobody. The knowledge architecture must emerge from observed knowledge flows, not from ideal organizational charts.*

---

### Organizational Memory Theory

**Problem it solves:** Organizations repeatedly make the same mistakes, reinvent the same wheels, and lose institutional knowledge when people leave. Organizational memory theory studies how organizations encode, store, retrieve, and apply knowledge at the collective level — beyond any individual.

**Core ideas:**
- Memory types in organizations: individual, social, technological (systems), ecological (environment/artifacts)
- Knowledge can be tacit (know-how, hard to articulate) or explicit (documented)
- The tacit-explicit conversion cycle: socialization → externalization → combination → internalization (Nonaka's SECI model)
- Organizational forgetting: active (retiring documents, changing systems) and passive (people leaving, documents going stale)

**What OBA adopts:**
- **The SECI cycle as an OBA operational model.** OBA's mission is to convert tacit organizational knowledge into explicit Brain knowledge:
  - Socialization → meetings and conversations that agents observe
  - Externalization → agents writing what they heard into documents
  - Combination → agents synthesizing multiple documents into analyses
  - Internalization → humans reading the Brain and gaining knowledge
- **Active forgetting as a design feature.** CAOS v1's archival process is exactly right. Forgetting (archival) is not a failure — it is healthy. Undated, stale knowledge is more dangerous than no knowledge.
- **The tacit knowledge problem.** Much organizational knowledge cannot be captured by observing meetings. OBA must make it structurally easy for humans to add tacit knowledge — friction-free contribution is a primary UX requirement.

**What OBA rejects:**
- **The assumption that explicit knowledge is better than tacit knowledge.** Some knowledge genuinely resists explicit articulation. OBA should capture explicit knowledge well and acknowledge when knowledge remains tacit.

**Timeless principle extracted:** *Organizational intelligence is only as powerful as the externalization process. An organization that cannot convert its members' tacit knowledge into explicit Brain knowledge will lose that knowledge whenever people leave.*

---

### Team Topologies

**Problem it solves:** As organizations scale, teams interacting with too many other teams in complex ways create cognitive load, slow delivery, and unclear ownership. Team Topologies provides a vocabulary for designing team interactions deliberately.

**Core ideas:**
- Four team types: Stream-aligned, Platform, Enabling, Complicated-subsystem
- Three interaction modes: Collaboration, X-as-a-Service, Facilitating
- Cognitive load as the primary design constraint
- Fast Flow: minimizing the friction for value delivery

**What OBA adopts:**
- **Agent types mapped to team types.** Platform agents (like Hermes) provide infrastructure for other agents. Stream-aligned agents (PA, PM, BI) deliver value to specific consumers. Enabling agents help users understand and use the system correctly.
- **Cognitive load as an agent design constraint.** An agent with too many tools, too many document types, and too large a SOUL.md has exceeded its cognitive load. This is the multi-agent equivalent of team topology overload.

**What OBA rejects:**
- **Direct mapping of Team Topologies to OBA.** Organizations are made of people with culture, politics, and ambiguity. Agent systems are governed configurations. The topology insights apply but the direct mapping is superficial.

**Timeless principle extracted:** *The organization of cognitive labor determines the organization of knowledge. Design agent boundaries to minimize cognitive load, not to mirror existing department structures.*

---

## V. Software Architecture

### Domain-Driven Design (DDD)

**Problem it solves:** Large systems built without a shared domain model fragment into incompatible subsystems that each use different vocabulary, different data models, and different rules for the same business concepts. DDD centers the entire technical design around a shared, precise understanding of the business domain.

**Core ideas:**
- Ubiquitous Language: the same terms used in code, conversation, and documentation — no translation layer
- Bounded Context: a logical boundary within which a particular domain model is valid and consistent
- Aggregates: clusters of domain objects treated as a single unit for consistency
- Domain Events: significant things that happen in the domain, represented as first-class objects
- Context Maps: how different bounded contexts interact and integrate

**What OBA adopts:**
- **Ubiquitous Language as an OBA core requirement.** The canonical vocabulary in OBA's core ontology must match the terms used by the organization's humans in daily conversation. Mismatches between the ontology and human speech indicate a bad knowledge model.
- **Bounded Contexts as knowledge domains.** Each knowledge domain in OBA (Engineering, Finance, Operations, etc.) is a bounded context with its own valid vocabulary and document types. Relationships between contexts are explicit, not implicit.
- **Domain Events as the OBA event model.** Every significant change in the Brain is a domain event: `DocumentCreated`, `ClaimSuperseded`, `DisputeRaised`, `EntityResolved`. These events are the mechanism for triggering cross-domain reactions.

**What OBA rejects:**
- **The aggregate as a knowledge unit.** In DDD, aggregates enforce transactional consistency. In a knowledge system, consistency is managed through governance, not transactions. Forcing the aggregate pattern onto knowledge would over-constrain authoring.

**Timeless principle extracted:** *A shared language is the foundation of shared understanding. Any knowledge system that allows the same concept to be called by different names in different contexts has not solved the knowledge problem — it has hidden it.*

---

### Event-Driven Architecture (EDA)

**Problem it solves:** Systems with tight coupling — where change in one component requires immediate changes in many others — are fragile and slow to evolve. EDA decouples producers and consumers through events, allowing each to evolve independently.

**Core ideas:**
- Events as the source of record (event sourcing)
- Producers emit events; consumers react to events
- Event store: an immutable, append-only log of all events
- Temporal decoupling: producers and consumers do not need to be available at the same time
- Event replay: the current state can be reconstructed by replaying historical events

**What OBA adopts:**
- **The Brain's git log as an event store.** Every commit is an event. The current state of the Brain is the result of replaying all commits. This is event sourcing implemented with Git — elegant and already present in CAOS v1.
- **Domain Events as cross-domain triggers.** When a Decision is captured (event: `DecisionCreated`), it may trigger downstream actions: update the relevant Project document, notify the appropriate team, flag any open Risk that the decision resolves.
- **Append-only semantics for the audit trail.** Documents are superseded, not deleted. Events are appended, not edited. The immutability of the historical record is the foundation of auditability.

**What OBA rejects:**
- **Full event sourcing as the primary storage model.** Reconstructing the current Brain state from an event log is computationally expensive and fragile. Git provides event sourcing semantics, but the materialized documents (the working tree) are the primary read model.

**Timeless principle extracted:** *Every change in an organization's knowledge state is an event that may have consequences across the organization. These events must be explicit, ordered, and permanently recorded.*

---

### Hexagonal Architecture (Ports and Adapters)

**Problem it solves:** Systems that tightly couple business logic to infrastructure (specific databases, specific APIs, specific UI frameworks) cannot be tested in isolation, cannot change their infrastructure, and cannot be understood without understanding the infrastructure. Hexagonal architecture places business logic at the center, accessed through defined ports, with adapters that translate between port contracts and external systems.

**Core ideas:**
- The Hexagon: the core domain logic, entirely free of infrastructure concerns
- Ports: defined interfaces that the core uses to interact with the outside world (inbound: API calls, outbound: database writes)
- Adapters: implementations of those interfaces for specific technologies (REST adapter, SQL adapter, in-memory adapter for tests)
- Technology independence: the core works correctly regardless of which adapter is plugged in

**What OBA adopts:**
- **The Knowledge Core as the hexagon.** OBA's knowledge model — entities, claims, relationships, provenance, lifecycle — must be defined independently of any specific storage technology. Whether the Brain is stored in Git+Markdown, a graph database, or a vector store is an adapter decision, not a core decision.
- **Storage adapters as pluggable infrastructure.** OBA defines a Knowledge Store Port. Implementations include: Git+Markdown Adapter (current CAOS), Graph DB Adapter (for OBA Scale 2), Vector DB Adapter (for semantic search), Relational DB Adapter (for structured queries).
- **Agent adapters.** Each AI provider (Claude, GPT, Gemini, DeepSeek) is an adapter implementing the Agent Port. Changing AI vendors does not require changing the knowledge architecture.

**What OBA rejects:**
- **Any specific storage technology as a core requirement.** CAOS v1 makes Git+Markdown a core principle. This is excellent for adoption simplicity but it leaks infrastructure into the core. OBA separates the principle (persistent, versioned, human-readable storage) from the implementation (Git+Markdown is the reference implementation).

**Timeless principle extracted:** *The knowledge model must be portable. Any architecture that cannot survive a change in its storage technology has confused implementation with design.*

---

### Capability-Based Design

**Problem it solves:** Systems designed around specific implementations become obsolete when the implementation changes. Capability-based design defines what a system can DO independently of HOW it does it, allowing the implementation to evolve while the capability contract remains stable.

**Core ideas:**
- Capabilities: abstract definitions of what the system can accomplish
- Capability levels: basic (must have), standard (expected), advanced (differentiating)
- Capability maturity model: tracking how well each capability is implemented
- Capability evolution: upgrading implementation without changing the capability definition

**What OBA adopts:**
- **The Capability Model as OBA's primary interface specification.** Instead of specifying what tools or technologies OBA uses, OBA specifies what it can DO: `CanStoreKnowledge`, `CanRetrieveByEntity`, `CanRetrieveBySemanticSimilarity`, `CanTraceProvenance`, `CanResolveDispute`, `CanAuditChange`. Each capability has a minimum implementation requirement and an advanced implementation path.
- **Capability maturity levels for organizations adopting OBA.** OBA doesn't require all capabilities at launch. Organizations can adopt OBA incrementally, starting with Level 1 capabilities and progressing as the system matures.

**What OBA rejects:**
- **Capability-washing.** Declaring a capability that is not actually implemented, because it sounds good. Every declared OBA capability must have a reference implementation test.

**Timeless principle extracted:** *Design for what you can do, not for how you do it. The architecture lives longer than any specific technology.*

---

## VI. Governance

### Information Governance

**Problem it solves:** Uncontrolled information assets create legal risk, compliance exposure, operational confusion, and distrust. Information governance establishes who is responsible for what information, what rules apply to it, and how violations are detected and remediated.

**Core ideas:**
- Data ownership: every piece of information has a responsible human owner
- Stewardship: the operational responsibility to maintain information quality
- Policy: the rules that govern how information can be used, shared, and retained
- Lineage: tracking information from origin through all transformations
- Data quality management: completeness, accuracy, consistency, timeliness

**What OBA adopts:**
- **Hierarchical ownership with stewardship delegation.** The Principal owns the Brain strategically. KB Stewards own it operationally. Domain stewards own their specific knowledge domains. This hierarchy scales from 5-person startups to enterprise corporations.
- **Information policies as OBA modules.** OBA's core defines the governance model. Industry-specific policies (GDPR for European companies, HIPAA for healthcare, SOC2 for SaaS) are policy modules that plug into the governance model without changing it.
- **Data quality as a governance metric, not a technical metric.** Quality is measured by whether the information can support the decisions it is meant to inform — not by schema validation alone.

**What OBA rejects:**
- **Governance-as-bureaucracy.** Heavy governance processes with committees, approval chains, and compliance theatre create organizations that govern knowledge instead of using it. OBA's governance must be the minimum necessary to maintain trust and quality.

**Timeless principle extracted:** *Every piece of organizational knowledge has a human ultimately responsible for its accuracy. When no one is responsible, the knowledge degrades to noise.*

---

### Security Classification

**Problem it solves:** Not all organizational knowledge should be accessible to all organizational participants. Without classification, everything is either locked down (paralysis) or wide open (exposure). Classification creates a gradient of access appropriate to the sensitivity of the information.

**Core ideas:**
- Classification levels: Public, Internal, Confidential, Restricted (or variants)
- Clearance levels: what level of classification each participant may access
- Need-to-know: even cleared participants only access information relevant to their work
- Declassification: rules for when information can be moved to a lower classification level
- Handling requirements: how each classification level may be stored, transmitted, shared

**What OBA adopts:**
- **A four-level classification model as an OBA standard.** Every Brain document carries a `classification` field: `public` | `internal` | `confidential` | `restricted`. Default is `internal`. Agents may only read documents at or below their clearance level.
- **Classification as a dimension of knowledge tiers.** Knowledge tier (operational/analytical/institutional/permanent) and classification (public through restricted) are orthogonal — any combination is valid. A permanent, public document (public mission statement) is different from a permanent, restricted document (board-level strategy).
- **Declassification as a governed process.** Documents should become less restricted over time as their sensitivity diminishes (e.g., a Q2 competitive analysis might be Confidential when created and Internal a year later).

**What OBA rejects:**
- **Binary access control.** "Public or not" is too coarse for any real organization. "Everything is confidential" makes the system useless as a shared knowledge base.

**Timeless principle extracted:** *Knowledge access is not binary. Every knowledge system serving a real organization must have a gradient of access appropriate to the sensitivity and audience of each piece of knowledge.*

---

### Auditability and Versioning

**Problem it solves:** Knowledge systems that cannot answer "what did we know, when, and why did we believe it?" cannot support accountability, compliance, or learning from the past. Auditability is not a retrospective concern — it must be designed in from the start.

**Core ideas:**
- Immutable audit log: every write operation is recorded and cannot be modified retroactively
- Tamper evidence: detecting unauthorized modifications to the audit record
- Temporal queries: "what was the state of knowledge X on date Y?"
- Semantic versioning for schemas: structured, machine-readable schema evolution

**What OBA adopts:**
- **Git as the primary auditability mechanism.** Git's content-addressed storage provides both immutability and tamper evidence. Every commit has a SHA that changes if any ancestor is modified. This is the CAOS v1 design — correctly chosen.
- **Semantic versioning for the OBA schema.** The core OBA schema is versioned as MAJOR.MINOR.PATCH. Breaking changes increment MAJOR. All OBA instances must declare which schema version they implement. This enables long-term compatibility management.
- **Point-in-time queries as a capability requirement.** OBA must support: "What did we know about Entity X on date Y?" This is answered via the git log — but the query interface must make this accessible without git expertise.

**What OBA rejects:**
- **Append-only logs without indexed access.** An audit log that can only be read sequentially is operationally useless. The audit trail must support structured queries.

**Timeless principle extracted:** *Accountability requires that the past be readable. Every knowledge system must record not just what is currently believed, but what was believed in the past, and why it changed.*

---

## Phase 0 Synthesis: Timeless Principles for OBA

Having studied these frameworks, the following are the principles that survive abstraction — they hold regardless of scale, industry, or technology:

1. **Entities over documents.** The primary unit of knowledge is an entity, not a document. Documents are containers for claims about entities.

2. **Relationships are first-class.** Every typed relationship between entities carries as much information as the entities themselves. An untyped `related` list is not a knowledge graph.

3. **Provenance is required.** Every knowledge claim must carry its evidence chain. Without provenance, trust cannot be computed and errors cannot be traced.

4. **Authority is explicit and hierarchical.** When claims conflict, a defined hierarchy determines which survives. This hierarchy is an organizational declaration, not a technical default.

5. **Knowledge has temporal validity.** Facts decay. Freshness is a required property. Stale knowledge without explicit staleness indicators is false knowledge.

6. **Governance scales through delegation.** One KB Steward cannot govern a large organization's knowledge. Governance must be delegable to domain stewards while maintaining coherent global policies.

7. **The audit trail is inviolable.** Every write is a permanent record. History is immutable. Accountability requires this.

8. **Separation of core and adapter.** The knowledge model is independent of storage technology. Storage adapters change; the knowledge model persists.

9. **Capabilities over implementations.** OBA defines what it can do, not how it does it. Implementations change. Capabilities endure.

10. **Shared vocabulary is a prerequisite.** A knowledge system that allows synonym proliferation has not solved the knowledge problem.

11. **Access is a gradient, not a binary.** Security classification is a dimension of every knowledge object, not an afterthought.

12. **Memory is typed.** Semantic, episodic, and procedural memory require different governance, different storage, and different retrieval mechanisms.

13. **Events drive the system.** Every significant knowledge state change is a domain event. These events trigger downstream effects explicitly.

14. **Cognitive load determines agent design.** Agent boundaries are set to match cognitive load capacity, not organizational charts.

15. **The organization's communication structure determines its knowledge structure.** Design knowledge domains to reflect actual knowledge flow, not aspirational org charts.

---

*OBA Phase 0 — Research  
Status: Complete*
