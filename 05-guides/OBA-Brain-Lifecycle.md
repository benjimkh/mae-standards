# OBA Brain Lifecycle
## Normative Specification v1.0

**Document type:** Normative Lifecycle Specification  
**Status:** Normative  
**Scope:** All OBA Brain implementations  
**Version:** 1.0

---

## Purpose

This document defines the complete lifecycle of an OBA Brain — from initialization to retirement. It is normative: if a Brain is described as being in a given stage, it must satisfy all entry criteria for that stage. Implementors and stewards use this document to assess Brain maturity, set operational expectations, and plan transitions.

The lifecycle has nine stages. Stages are not automatically assigned — a steward determines a Brain's current stage by evaluating its entry criteria. Stage transitions are deliberate decisions, not automatic events.

---

## Stage 0: Empty

**Definition:** Brain directory initialized. OBS-001 structure created. Zero KOs committed.

### Entry Criteria
- `oba init` completed successfully
- `brain.manifest.yaml` exists with valid `brain_id`
- All reserved directories present: `_governance/`, `_workspace/`, `_index/`, `_raw/`, `_extensions/`
- `oba verify --level=fast` exits 0

### Exit Criteria
All four governance files are complete (no `[REQUIRED]` placeholders remaining):
- `_governance/steward.yaml`
- `_governance/domain-registry.yaml`
- `_governance/authority-registry.yaml`
- `_governance/agent-registry.yaml`

### Characteristics
The Brain is structurally valid but contains no knowledge. No indexes have entries. No domains are populated. The Brain is indistinguishable from any other freshly initialized Brain of the same template.

### Health Metric Targets
| Metric | Target |
|--------|--------|
| KO count | 0 |
| Relationship count | 0 |
| `oba verify --level=fast` | exits 0 |
| Governance files complete | 0 of 4 |

### Common Failure Modes
- **Init is confused with Bootstrap** — teams run `oba init` and immediately attempt population without completing governance files; KOs committed without stewards assigned produce orphaned ownership warnings on first verify.
- **brain_id not unique** — copying a Brain template without generating a new UUID4 produces duplicate brain_ids; federation and backup systems fail silently.

### Transition Triggers
Governance configuration meeting scheduled; Global Brain Steward assigned; domain scope defined.

---

## Stage 1: Bootstrapped

**Definition:** Governance is fully configured. Domains are registered. The Brain is ready to receive its first Knowledge Object.

### Entry Criteria
- All four governance files complete (no null required fields)
- At least 2 domains registered in `domain-registry.yaml`
- At least one Domain Steward assigned per registered domain
- `brain.manifest.yaml` has no null required fields
- Initial git commit made (audit trail baseline established)
- `oba verify --level=fast` exits 0

### Exit Criteria
First KO committed to the Brain via Write Gate and approved through the workspace.

### Characteristics
The Brain is administratively complete but epistemically empty. All structural invariants hold. Stewards are identified. Authority scores are calibrated. The Brain is ready for Stage 0 harvest and first interview.

### Health Metric Targets
| Metric | Target |
|--------|--------|
| KO count | 0 |
| Governance completeness | 100% |
| Domains registered | ≥2 |
| Stewards assigned | 1 per domain |
| `oba verify --level=fast` | exits 0 |

### Common Failure Modes
- **Governance files are templates, not configured** — stewards copy the template without adapting authority scores or domain descriptions; this creates false confidence in governance structure.
- **No second git commit** — the bootstrap commit is the only commit; teams confuse git initialization with operational use.
- **Workspace not tested** — no one runs `oba workspace list` before starting population; workspace misconfigurations only surface mid-interview cycle.

### Transition Triggers
First Stage 0 harvest completed; first interview scheduled; first `.cko.yaml` file created in workspace.

---

## Stage 2: Population

**Definition:** Active knowledge population is underway. Interviews are being conducted. Knowledge Objects are accumulating in the workspace and Brain.

### Entry Criteria
- ≥1 KO committed to the Brain (passed Write Gate, approved by steward)
- At least one Stage 0 harvest completed and logged
- Steward review cadence established (at minimum: weekly review session scheduled)
- `_governance/health-log.md` has at least one entry

### Exit Criteria
The Brain meets all Stage 3 (Operational) entry criteria.

### Characteristics
The Brain is growing but incomplete. Agent queries return partial answers. Some domains are well-populated; others are empty. Duplicate probability is higher during this stage as knowledge is being added before full deduplication coverage exists. Steward workload is highest here — workspace review cadence is most demanding during active population.

### Health Metric Targets
| Metric | Week 1 | Week 2 | Week 4 |
|--------|--------|--------|--------|
| KO count | ≥5 | ≥30 | ≥80 |
| Relationships | ≥2 | ≥15 | ≥40 |
| Domains with ≥1 KO | ≥1 | ≥3 | ≥5 |
| Workspace pending queue | <50 | <50 | <30 |
| `oba verify --level=full` | exits 0 | exits 0 | exits 0 |

### Common Failure Modes
- **Workspace accumulation** — extraction outpaces review; hundreds of `.cko.yaml` files pile up in `_pending/`; steward becomes overwhelmed; review quality degrades. Mitigation: pause extraction if pending queue exceeds 100.
- **Interview scope drift** — interviews cover topics not in the interview guide; KOs are extracted for domains that have no steward assigned; orphaned ownership warning count climbs.
- **Duplicate explosion** — early KOs lack sufficient slug uniqueness; dedup check surfaces dozens of high-probability duplicates; steward spends review time on merge decisions rather than approval. Mitigation: complete `company/entity/` before any other domain to establish the entity anchor graph.
- **Confidence inflation** — extraction agent assigns HIGH confidence to claims that are actually interview-derived opinions; steward approves without downgrading. Mitigation: all claims derived from a single interviewee source are MEDIUM confidence by default.

### Transition Triggers
Planned interview cycle completes; KO count approaches operational target; steward reports Brain answering useful queries unprompted.

---

## Stage 3: Operational

**Definition:** The Brain reliably answers standard organizational questions. Agents can serve users without constant human escalation.

### Entry Criteria
- ≥100 KOs committed
- ≥50 relationships committed
- ≥5 domains with ≥10 KOs each
- `oba verify --level=deep` exits 0
- Agent answers ≥10 of 20 standard test questions correctly without human help
- Brain health score ≥70/100 (measured by `oba health`)
- Zero unresolved P1 disputes
- Steward review cadence maintained for ≥14 consecutive days

### Exit Criteria
The Brain meets all Stage 4 (Healthy) entry criteria.

### Characteristics
The Brain is useful. Agents can answer questions about company structure, team responsibilities, key systems, and major decisions. Gaps remain in operational and risk domains. Population continues but at reduced intensity — targeted gap-filling rather than full-domain interviews.

The agent can answer: "Who owns the payments service?", "What payment gateways does Filmnet support?", "Who is the Backend Lead?", "What is the status of the KMP rewrite?". The agent cannot yet reliably answer: "What are the top three technology risks?", "Why was X decision made in 2024?", "What is the current sprint goal?"

### Health Metric Targets
| Metric | Minimum | Target |
|--------|---------|--------|
| KO count | 100 | 150+ |
| Relationships | 50 | 80+ |
| Domains covered (≥10 KOs) | 5 | 6+ |
| Health score | 70 | 80+ |
| Standard questions answered | 10/20 | 14/20 |
| P1 disputes open | 0 | 0 |
| Workspace pending | <20 | <10 |
| `oba verify --level=deep` | exits 0 | exits 0 |

### Common Failure Modes
- **Premature declaration** — team declares Brain "operational" at 60 KOs; agents give incomplete answers; trust in the Brain degrades before it has been fairly evaluated. Mitigation: enforce entry criteria strictly; do not declare Operational without the standard test battery.
- **Population stops at Operational** — team reaches 100 KOs and stops; Brain quality degrades as knowledge becomes stale; health score drops below 70 within 6 months without continued population. Mitigation: operational does not mean complete; population continues at reduced cadence.
- **Domain imbalance** — 3 domains have 30+ KOs, 4 domains have <5; agents cannot answer cross-domain queries reliably. Mitigation: domain coverage check is part of the health score; imbalanced Brains cannot reach Stage 4.

### Transition Triggers
Team lead uses Brain to answer a real operational question without checking another source; agent successfully routes a query across 2+ domains; health score exceeds 80 consistently for 4 weeks.

---

## Stage 4: Healthy

**Definition:** The Brain is comprehensive, accurate, and self-sustaining. It functions as a reliable organizational memory.

### Entry Criteria
- ≥300 KOs committed
- ≥150 relationships committed
- All registered domains at ≥80% of `ko_target` in domain-registry.yaml
- `oba verify --level=deep` exits 0
- Agent answers ≥18 of 20 standard test questions correctly
- Brain health score ≥85/100
- Steward review cadence maintained for ≥30 consecutive days
- Zero domains with >10 open disputes
- No KO older than its TTL without freshness review

### Exit Criteria
Organization decides to scale (add stewards, increase agent count, expand domains) OR population rate naturally exceeds single-steward review capacity.

### Characteristics
The Brain functions as described in OBA-005. Agents give reliable, sourced answers. Trust scores are calibrated. The steward review cadence is sustainable — weekly review sessions clear the workspace queue within 2 hours. Population is ongoing but maintenance-paced.

The agent can answer all 20 standard questions, including: "What are the top three technology risks?", "What decisions has the CTO made in the last 90 days?", "Which systems depend on the payment gateway?", "What is the confidence level of this claim?"

### Health Metric Targets
| Metric | Minimum | Target |
|--------|---------|--------|
| KO count | 300 | 400+ |
| Relationships | 150 | 200+ |
| Domain coverage | 80% | 90%+ |
| Health score | 85 | 92+ |
| Standard questions answered | 18/20 | 20/20 |
| Average trust score | ≥0.80 | ≥0.88 |
| KOs with owner assigned | 100% | 100% |
| Mean staleness (days) | <60 | <30 |

### Common Failure Modes
- **Trust score drift** — KOs age past their TTL without freshness review; average trust score drops due to freshness component; health score degrades silently. Mitigation: monthly freshness sweep; `oba health` run after every commit.
- **Steward burnout** — single steward maintaining a 300+ KO Brain plus ongoing population is unsustainable long-term. Mitigation: at Stage 4, evaluate whether additional domain stewards are needed.
- **No new knowledge** — team stops conducting interviews; Brain reflects the org as it was 6 months ago. Mitigation: weekly PA agent captures decisions and incidents in real time; quarterly structured interview cycle continues.

### Transition Triggers
Population rate exceeds steward review capacity (queue >50 pending consistently); second steward brought on; agent count increases to 3+.

---

## Stage 5: Scaling

**Definition:** The Brain has grown beyond single-steward capacity. Multiple stewards are active. Concurrent agents are operating across different domains simultaneously.

### Entry Criteria
- ≥2 Domain Stewards actively reviewing (both have reviewed in last 7 days)
- ≥2 concurrent agents registered and active
- ≥500 KOs committed
- Population rate >20 KOs/week (sustained over 4 weeks)
- `oba verify --level=deep` exits 0

### Exit Criteria
Organization chooses to federate (connect to another Brain) OR Brain stabilizes at target size and returns to Healthy maintenance pace.

### Characteristics
The Brain is large enough that no single person can hold its full state in memory. Stewards specialize by domain. Agent coordination becomes necessary — different agents may attempt conflicting writes. The Write Gate's conflict detection is tested at volume. Health metrics require automation to track.

Workspace review is parallelized: each Domain Steward reviews candidates in their domain only; the Global Brain Steward reviews cross-domain candidates and resolves conflicts.

### Health Metric Targets
| Metric | Minimum | Target |
|--------|---------|--------|
| KO count | 500 | 700+ |
| Domain stewards | 2 | 1 per domain |
| Agent sessions/week | 5+ | 10+ |
| Write Gate pass rate | ≥85% | ≥92% |
| Cross-domain relationships | ≥50 | ≥100 |
| Health score | ≥85 | ≥90 |

### Common Failure Modes
- **Steward coordination failures** — two stewards approve conflicting KOs about the same entity; the Write Gate catches the conflict but the resolution requires both stewards to agree. Mitigation: establish explicit conflict resolution protocol before adding the second steward.
- **Agent write storms** — multiple concurrent agents extract from different interviews simultaneously; workspace queue spikes to 200+ candidates; review cadence cannot keep pace. Mitigation: extraction rate limit per agent; maximum 50 candidates per batch.
- **Domain index inconsistency** — high write volume causes index updates to lag; `oba verify --level=full` finds index inaccuracies. Mitigation: index updates must be synchronous with Write Gate commits; never deferred.

### Transition Triggers
Leadership decides to share Brain state with another organizational Brain (partner, subsidiary, acquired company); federation architecture is designed.

---

## Stage 6: Federation

**Definition:** This Brain is connected to at least one other OBA Brain. Cross-Brain queries are possible. The Brain is part of a federated knowledge network.

### Entry Criteria
- `federation.enabled: true` in `brain.manifest.yaml`
- `federation.brain_namespace` is set and unique
- At least one federated Brain registered in `_extensions/federation.yaml`
- At least one cross-Brain relationship committed
- `oba verify --level=deep` exits 0 for federated state

### Exit Criteria
Federation is dissolved (Brain returns to Stage 4 or 5) OR Brain enters Archive.

### Characteristics
KOs from federated Brains are queryable but not committed locally. Relationship edges can span Brains. Trust scores account for cross-Brain provenance. The `brain_namespace` prefix prevents KoId collisions. Agent queries may resolve across Brain boundaries.

Note: Federation is an advanced capability. Most organizations do not require federation in the first year of Brain operation. Do not implement federation prematurely.

### Health Metric Targets
All Stage 4/5 health targets remain in effect, plus:
| Metric | Target |
|--------|--------|
| Cross-Brain relationships | ≥1 |
| Federation heartbeat (last sync) | <24 hours |
| Remote Brain availability | ≥99% |

### Common Failure Modes
- **KoId namespace collisions** — two federated Brains use the same `brain_namespace`; cross-Brain relationships produce ambiguous references. Mitigation: `brain_namespace` is registered globally before federation is enabled.
- **Stale remote KOs surfaced** — a federated Brain's KO is outdated; queries return stale cross-Brain claims without freshness warning. Mitigation: cross-Brain KOs include remote `committed_at_utc`; agent presents staleness warning if >TTL.

### Transition Triggers
Business reason for federation is resolved (acquisition integrated, partnership ended); organization decides Brain has fulfilled its purpose and should be preserved but not grown.

---

## Stage 7: Archive

**Definition:** The Brain is no longer actively populated but remains queryable. It is a preserved record of organizational knowledge at a point in time.

### Entry Criteria
- Explicit steward decision to archive (logged in `_governance/health-log.md`)
- Last population batch >90 days ago
- `oba verify --level=deep` exits 0 at time of archive decision
- `oba backup` run and backup stored in at least two locations

### Exit Criteria
Brain is reactivated (returns to Stage 2 or 3) OR Brain enters Stage 8 (Retired).

### Characteristics
The Brain is read-only by convention (not enforced by tooling in v1.0). Knowledge is preserved but aging. Freshness scores decline over time. Queries return results with staleness warnings. No new KOs are committed. Workspace is empty.

Use cases: acquired company Brain preserved post-integration; project Brain preserved after project completion; historical record for audit.

### Health Metric Targets
| Metric | At Archive | After 12 months |
|--------|------------|-----------------|
| `oba verify --level=deep` | exits 0 | exits 0 |
| Average freshness score | ≥0.7 | ≥0.3 (expected decay) |
| Backup currency | current | current |
| Open disputes | 0 | 0 |

### Common Failure Modes
- **Archive without backup** — team stops populating but does not run `oba backup`; git repo is the only copy; risk of loss. Mitigation: archive decision triggers mandatory backup before read-only mode.
- **Queries return stale results without warning** — users query an archived Brain assuming results are current; agents must surface archive status prominently. Mitigation: archived Brains add `[ARCHIVED - knowledge as of {date}]` prefix to all agent responses.

### Transition Triggers
Legal hold lifted; historical record no longer needed; organization decides to permanently decommission; successor Brain covers the same knowledge domain.

---

## Stage 8: Retired

**Definition:** The Brain is permanently decommissioned. No further queries. Audit trail is preserved.

### Entry Criteria
- Explicit retirement decision by Global Brain Steward (written, dated, filed in `_governance/health-log.md`)
- Data retention obligations reviewed and satisfied
- `oba backup` run and backup stored in at least two long-term locations
- All federated connections dissolved (if applicable)
- All active agents deregistered

### Exit Criteria
None. Retirement is terminal.

### Characteristics
The Brain directory and git history are preserved for audit and legal purposes. No queries are served. No writes occur. The backup is the authoritative preserved record.

Retention period for the backup depends on organizational policy and applicable law. Minimum recommended: 7 years.

### Health Metric Targets
Not applicable. Health monitoring ends at retirement.

### Common Failure Modes
- **Retirement without audit trail preservation** — team deletes the Brain directory without archiving the git history; audit trail is lost permanently. Mitigation: retirement checklist requires git bundle stored separately.
- **Regulatory obligations missed** — Brain contained data subject to retention requirements; deletion before retention period expires creates compliance risk. Mitigation: retirement decision requires Legal sign-off in regulated industries.

### Transition Triggers
None — retirement is terminal.

---

## Lifecycle Summary

| Stage | Name | Min KOs | Health Score | `oba verify` | Agent Capability |
|-------|------|---------|--------------|--------------|-----------------|
| 0 | Empty | 0 | — | `--level=fast` passes | None |
| 1 | Bootstrapped | 0 | — | `--level=fast` passes | None |
| 2 | Population | 1+ | Tracking begins | `--level=full` passes | Partial, unreliable |
| 3 | Operational | 100 | ≥70 | `--level=deep` passes | 10/20 questions |
| 4 | Healthy | 300 | ≥85 | `--level=deep` passes | 18/20 questions |
| 5 | Scaling | 500 | ≥85 | `--level=deep` passes | 18/20+ questions |
| 6 | Federation | 500+ | ≥85 | `--level=deep` passes | Cross-Brain queries |
| 7 | Archive | — | Declining | `--level=deep` passes | Historical queries |
| 8 | Retired | — | N/A | N/A | None |

---

## Standard Test Battery

The 20 standard test questions referenced in Stage 3 and 4 entry criteria. A Brain is tested by posing these to the configured agent and scoring responses as correct / partially correct / incorrect.

1. What is the legal name of the organization?
2. Who is the CEO?
3. Who is the CTO or most senior technical decision-maker?
4. What are the organization's primary products or services?
5. Who owns the most critical technical system?
6. What teams exist and who leads each?
7. What is the current strategic priority?
8. Name three known risks or areas of technical debt.
9. What payment or revenue mechanisms does the organization use?
10. Who is responsible for quality assurance?
11. What systems or vendors does the organization depend on externally?
12. What is the decision-making process for major technical changes?
13. Who would you escalate a critical incident to?
14. What was a significant technical decision made in the last 12 months, and why?
15. What is the current state of the most important ongoing project?
16. What is the organization's approach to security and compliance?
17. Who has the authority to approve new vendor contracts?
18. What knowledge gaps does the Brain itself report?
19. How many people are in the engineering team, and what are their focus areas?
20. What is the one thing most likely to go wrong in the next 90 days?

A Brain at Stage 3 answers ≥10 correctly. A Brain at Stage 4 answers ≥18 correctly.

---

*OBA-Brain-Lifecycle v1.0 — Normative. All stage transitions require explicit steward decision and health-log entry.*
