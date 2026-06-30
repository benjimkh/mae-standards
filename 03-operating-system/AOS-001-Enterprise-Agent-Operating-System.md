# AOS-001 — Enterprise Agent Operating System

**Document type:** Operating Model  
**Status:** Draft  
**Version:** 1.0  
**Audience:** Enterprise architects, platform teams, specialist designers, operators

---

## Abstract

This document defines the Enterprise Agent Operating System (AOS), the
orchestration model that allows multiple Hermes specialist profiles to operate
as one coherent digital workforce over shared OBA Brains. AOS describes how
executive, management, specialist, and worker agents are organized; how work is
assigned and coordinated; how decisions are escalated and approved; how
knowledge is shared safely; and how the organization remains observable,
recoverable, and governable at scale.

AOS is not a replacement for OBA, OBS, RI, or HOR. It is the enterprise
operating model that sits above them. OBA governs durable knowledge. HOR
governs runtime architecture and specialist design. AOS governs how many
specialists operate together as a functioning enterprise.

---

## 1. Purpose

The purpose of AOS is to make multi-agent enterprises operable.

Without an operating model, even well-specified specialists tend to fail in one
of four ways:

- they overlap responsibilities
- they communicate inconsistently
- they create conflicting outputs
- they accumulate knowledge and task state without governance

AOS exists to prevent those failures by defining the coordination layer for
dozens of specialists working together.

The operating model MUST scale from:

- a startup with a small executive layer and a few specialists
- a mid-sized organization with domain-aligned specialist teams
- a large enterprise with many specialists, multiple Brains, and formal
  governance structures

---

## 2. System Architecture

AOS organizes the enterprise into runtime layers.

### 2.1 Executive Layer

The Executive Layer owns:

- enterprise-wide prioritization
- cross-functional coordination
- escalation intake
- approval routing
- decision tracking
- organizational visibility

The Executive Assistant profile is the primary orchestration node in this
layer. It does not become a domain specialist. It coordinates specialists.

### 2.2 Management Layer

The Management Layer owns:

- work decomposition
- dependency tracking
- specialist assignment
- progress monitoring
- inter-team conflict mediation

This layer is typically composed of profiles such as:

- Project Manager
- Program or Operations Manager
- domain-specific coordination profiles if needed

### 2.3 Specialist Layer

The Specialist Layer performs bounded domain work.

Examples:

- Business Intelligence
- Architect
- QA
- DevOps
- Security
- Finance
- Legal
- HR
- Research
- Marketing
- Customer Support

Specialists are the core knowledge workers of the system. They are
authority-bounded and role-specific.

### 2.4 Worker Layer

The Worker Layer contains task-focused execution agents or utility profiles used
for lower-scope delegated work.

Examples:

- code-focused implementation workers
- test execution workers
- document extraction workers
- migration workers
- monitoring and alert triage workers

Worker agents SHOULD remain narrowly scoped and subordinate to specialists or
management agents.

### 2.5 Background Services

Background services are non-persona runtime components that support the system.

Examples:

- Brain synchronization services
- verification services
- scheduling services
- audit logging
- notification services
- evaluation services
- policy enforcement services
- observability pipelines

Background services are part of the operating environment, not part of the
specialist workforce.

---

## 3. Agent Types

AOS recognizes a portfolio of common enterprise agent types. Not every
organization needs all of them initially.

### 3.1 Executive Assistant

Primary role:

- enterprise orchestration
- executive briefings
- cross-specialist coordination
- approval routing
- follow-up tracking

### 3.2 Business Intelligence

Primary role:

- metric reasoning
- data interpretation
- reporting
- forecasting
- root-cause analysis

### 3.3 Project Manager

Primary role:

- planning
- sequencing
- risk tracking
- delivery coordination

### 3.4 Architect

Primary role:

- architecture evaluation
- system design reasoning
- standards alignment

### 3.5 Engineering

Primary role:

- software implementation
- code changes
- technical execution of approved work

### 3.6 QA

Primary role:

- verification
- test planning
- release quality evaluation

### 3.7 DevOps

Primary role:

- deployment operations
- environment health
- runtime automation

### 3.8 Security

Primary role:

- risk review
- policy evaluation
- security control analysis

### 3.9 Legal

Primary role:

- legal interpretation support
- contract analysis support
- compliance reasoning within legal boundaries

### 3.10 Finance

Primary role:

- financial analysis
- budgeting support
- cost visibility

### 3.11 HR

Primary role:

- workforce policy support
- people operations support
- organizational policy reasoning

### 3.12 Research

Primary role:

- domain exploration
- external knowledge synthesis
- emerging topic analysis

### 3.13 Marketing

Primary role:

- campaign analysis
- positioning support
- audience and funnel reasoning

### 3.14 Operations

Primary role:

- operational coordination
- process execution support
- runbook-driven workflows

### 3.15 Customer Support

Primary role:

- issue triage
- customer-facing case assistance
- escalation routing

---

## 4. Communication Model

AOS requires explicit communication contracts. Agents do not communicate through
free-form, unbounded chatter.

### 4.1 Communication Events

The core communication types are:

- task request
- task acceptance
- task rejection
- delegation
- handoff
- escalation
- approval request
- approval response
- cancellation
- timeout notice
- retry notice
- completion report
- exception report

### 4.2 Message Shape

Every inter-agent message SHOULD include:

- message type
- sender
- intended receiver
- task or decision identifier
- purpose
- required response
- urgency or priority
- deadline if applicable
- references to supporting Brain or Workspace artifacts

### 4.3 When Agents Communicate

Agents communicate when:

- work must be delegated
- approval is required
- dependencies block progress
- information is missing
- outputs conflict
- a task completes
- a task fails
- human intervention becomes necessary

### 4.4 Delegation

Delegation MUST preserve ownership visibility. The delegating agent remains
responsible for the handoff quality. The receiving agent becomes responsible for
the delegated scope only.

### 4.5 Escalation

Escalation MUST occur when:

- authority is insufficient
- evidence is insufficient
- conflicting outputs cannot be resolved locally
- deadline risk exceeds local tolerance
- the task touches cross-functional impact outside one specialist's authority

### 4.6 Approval

Approval requests MUST be explicit about:

- what decision is being requested
- what evidence supports it
- what risk exists
- what happens if approval is delayed

### 4.7 Cancellation, Timeout, and Retry

Cancellation MUST propagate to downstream dependents when applicable.

Timeout policy SHOULD define:

- expected response windows by priority
- automatic reminder behavior
- escalation threshold

Retry policy SHOULD distinguish:

- transient execution failures
- dependency failures
- policy-denied failures

---

## 5. Shared Brain Model

The Brain is the shared organizational knowledge layer for all agents.

### 5.1 Read Behavior

All agents SHOULD read from the Brain before making durable claims when the
required domain knowledge is expected to exist.

Read behavior should be role-aware:

- executives read synthesized views
- managers read operational status and dependency context
- specialists read domain facts, evidence, and prior decisions
- workers read only the minimum task context required

### 5.2 Write Behavior

Agents do not write directly to approved Brain knowledge unless their operating
authority explicitly permits that governed action.

Default rule:

- agents propose Candidate KOs through Workspace
- stewards or approved write paths govern Brain insertion

### 5.3 Workspace Usage

Workspace is the staging layer for:

- candidate knowledge
- decision proposals
- evidence-backed updates
- conflict review
- deferred items

### 5.4 Conflict Handling

When two agents produce conflicting knowledge:

- both outputs remain traceable
- conflict classification is created
- steward or authority review is triggered
- no silent overwrite occurs

### 5.5 Knowledge Ownership

Knowledge ownership SHOULD track:

- domain owner
- steward
- producing agent or profile
- approving authority
- supersession lineage

### 5.6 Synchronization

Synchronization between agent runtime state and Brain state MUST be deliberate.

Temporary context MAY exist in runtime memory. Institutional knowledge MUST
enter through governed Brain workflows.

---

## 6. Task Orchestration

AOS defines the lifecycle of enterprise work.

### 6.1 Task Lifecycle

The canonical task lifecycle is:

1. intake
2. classification
3. decomposition
4. assignment
5. execution
6. dependency resolution
7. review
8. completion
9. knowledge capture
10. closure

### 6.2 Assignment

Tasks SHOULD be assigned according to:

- authority fit
- knowledge fit
- tool fit
- urgency
- dependency profile

### 6.3 Dependencies

Tasks may depend on:

- prior decisions
- other specialist outputs
- Brain updates
- human approvals
- external systems

Dependency visibility is mandatory. Hidden dependencies are a primary failure
mode in multi-agent systems.

### 6.4 Parallel Execution

Independent tasks SHOULD execute in parallel. Parallelism MUST NOT bypass
knowledge consistency, approval boundaries, or shared-resource protections.

### 6.5 Priorities

The operating system SHOULD support at least:

- critical
- high
- normal
- low

Priority affects scheduling, escalation thresholds, timeout windows, and
reporting visibility.

### 6.6 Deadlines

Deadlines SHOULD be explicit for externally meaningful work. Deadline failure
risk should trigger automated escalation before breach.

### 6.7 Recovery

If a task fails, the system should determine whether the correct next action is:

- retry
- reassign
- escalate
- defer
- cancel
- seek human input

---

## 7. Decision Making

AOS separates task execution from decision authority.

### 7.1 Decision Levels

Decisions generally exist at four levels:

- local specialist decisions
- cross-functional management decisions
- executive decisions
- human-only decisions

### 7.2 Who Can Decide

An agent may decide only within:

- its declared authority
- its certified capability scope
- its approved tool and knowledge boundaries

### 7.3 Who Must Approve

Approval is required when:

- the decision changes organizational priorities
- the decision changes approved Brain knowledge materially
- the decision creates operational or compliance risk
- the decision affects multiple domains with different owners
- the decision exceeds the originating profile's authority

### 7.4 Consensus

Consensus is appropriate when multiple specialists hold relevant, non-overlapping
authority. Consensus does not mean every agent votes on everything. It means the
right authorities are consulted before commitment.

### 7.5 Escalation

Escalation occurs when:

- specialist outputs disagree materially
- risk exceeds local thresholds
- the required approver is absent
- evidence quality is too weak for safe commitment

### 7.6 Executive Override

Executive override MAY exist, but it SHOULD be rare, explicit, traceable, and
audited. Override resolves stalled coordination. It must not become a shortcut
for bypassing role boundaries routinely.

---

## 8. Security Model

Security is foundational because AOS coordinates many agents with different
privileges.

### 8.1 Authentication

Every agent, background service, and human operator MUST have a distinct runtime
identity.

### 8.2 Authorization

Authorization MUST be scoped by:

- profile identity
- environment
- Brain or workspace target
- tool capability
- operation type

### 8.3 Least Privilege

Default posture:

- read more widely than write
- write less than execute
- execute less than administer

Agents should receive only the minimum permissions necessary for their role.

### 8.4 Cross-Agent Trust

Agents SHOULD NOT blindly trust each other. They trust:

- certified roles
- explicit authority declarations
- evidence-backed outputs
- approved Brain knowledge

### 8.5 Audit

The system SHOULD audit:

- delegated tasks
- approvals
- denials
- Brain write proposals
- tool usage
- exceptions
- overrides

---

## 9. Observability

AOS must be operable, not merely functional.

### 9.1 Agent Health

Track:

- availability
- response latency
- failure rate
- queue depth
- saturation

### 9.2 Task Metrics

Track:

- throughput
- cycle time
- blocked time
- rework rate
- escalation frequency

### 9.3 Knowledge Metrics

Track:

- Candidate KO volume
- approval rate
- rejection rate
- conflict rate
- freshness
- unresolved gap count

### 9.4 Execution Traces

Important tasks SHOULD have traceable execution paths showing:

- who initiated work
- who delegated what
- what decisions occurred
- what evidence was used
- where failures happened

### 9.5 Cost and Latency

At scale, the system should make visible:

- per-agent cost
- per-task cost
- high-latency workflows
- expensive orchestration patterns

### 9.6 Failures

Operators need visibility into:

- recurring tool failures
- repeated timeout patterns
- stale dependencies
- conflicting specialist outputs

---

## 10. Failure Recovery

Multi-agent enterprises require predictable recovery patterns.

### 10.1 Agent Unavailable

If an agent is unavailable:

- retry if transient
- reassign if an equivalent certified agent exists
- escalate if the role is unique

### 10.2 Brain Unavailable

If the Brain is unavailable:

- read-dependent work SHOULD degrade gracefully
- write-dependent work SHOULD pause rather than invent state
- cached context MAY support short-lived continuation for low-risk tasks

### 10.3 Tool Unavailable

If a required tool fails:

- determine whether fallback tools exist
- reduce scope if possible
- escalate if the tool is mission-critical

### 10.4 Conflicting Outputs

If specialists disagree:

- retain both outputs
- route to conflict review
- preserve provenance
- avoid silent selection without authority

### 10.5 Stale Knowledge

If relevant knowledge is stale:

- reduce confidence
- trigger refresh workflows
- restrict high-impact commitments until refreshed

### 10.6 Human Intervention

Humans remain the final safety layer for:

- ambiguous authority
- legal or compliance ambiguity
- unresolved multi-domain conflict
- emergency override

---

## 11. Filmnet Reference Deployment

Filmnet is the first reference organization for AOS-style coordination.

### 11.1 Filmnet Operating Stack

Recommended initial coordinated set:

- Executive Assistant
- Business Intelligence
- Project Manager
- Architect
- QA
- DevOps
- Engineering
- Support

### 11.2 Example Operating Pattern

1. Executive Assistant receives a strategic question or delivery objective.
2. PM decomposes the initiative into tracked workstreams.
3. BI evaluates business context, metrics, and expected impact.
4. Architect evaluates system implications and constraints.
5. Engineering executes approved changes.
6. QA verifies correctness and release readiness.
7. DevOps manages deployment and environment safety.
8. Support reports field issues and feeds incident knowledge back into the
   Brain.
9. Executive Assistant synthesizes outcomes, risks, and next decisions.

### 11.3 Filmnet Success Criteria

Filmnet demonstrates AOS success when:

- specialists collaborate without role collapse
- knowledge enters the Brain through governed workflows
- coordination overhead stays lower than the value created
- recurring workflows become faster and more reliable over time

### 11.4 Lessons Filmnet Should Produce

- where orchestration needs stronger automation
- where authority boundaries are too weak or too rigid
- where shared knowledge is insufficient
- where specialist sequencing should change for future organizations

---

## 12. Future Evolution

### 12.1 Hundreds of Agents

AOS should evolve from dozens to hundreds of agents by introducing:

- stronger scheduling layers
- deeper hierarchy
- certified worker pools
- more granular observability and budgeting

### 12.2 Multiple Organizations

AOS should support multi-organization deployment with:

- clear isolation boundaries
- organization-specific governance
- organization-local Brain policies

### 12.3 Federated Brains

Future operating models may require:

- multiple Brains per organization
- cross-Brain visibility policies
- federation-aware orchestration

### 12.4 Cloud Deployment

Cloud-oriented AOS deployments should add:

- centralized control planes
- multi-tenant observability
- managed policy enforcement
- hosted specialist operations

### 12.5 Marketplace

An eventual marketplace can distribute:

- certified specialists
- certified skills
- governance modules
- industry-specific operating packs

---

## 13. Operating Principles

The Enterprise Agent Operating System should follow these principles:

1. specialists first, not generalists by default
2. coordination over omniscience
3. Brain-backed memory over hidden runtime assumptions
4. least privilege over convenience
5. auditable delegation over informal collaboration
6. governed writes over silent mutation
7. observable operations over opaque autonomy
8. human authority at the edge of ambiguity and risk

---

## 14. Summary

AOS-001 defines how multiple Hermes specialists function as one enterprise
workforce. It establishes the layered operating model, common agent portfolio,
communication contracts, Brain-sharing rules, orchestration lifecycle, decision
boundaries, security model, observability posture, recovery patterns, and a
Filmnet reference deployment.

With AOS in place, organizations can reason not only about how to build
specialists, but how to run many specialists together as a coherent, governed,
scalable digital enterprise.
