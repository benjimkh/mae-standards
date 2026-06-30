# Bootstrap an OBA Brain
## Canonical Step-by-Step Guide

**Document type:** Operational Guide  
**Applies to:** OBA v1.0-patch1, OBS-001 v1.0, oba-ri v1.0+  
**Audience:** Anyone creating a new Organizational Brain  
**Time to complete:** 2–4 hours to operational bootstrap; ongoing for population

---

## Overview

This guide takes you from nothing to a fully bootstrapped, governance-configured, OBS-001-compliant OBA Brain ready for knowledge population. Follow these steps in order. Every step has a binary exit criterion — either it is done or it is not. There is no partial credit.

The process:

```
Prerequisites → Install → Init → Configure Manifest → Configure Governance
→ Create Domains → Git Commit → [Repeat:] Harvest → Interview → Extract
→ Workspace Review → Commit → Verify
```

---

## Step 0: Prerequisites

**Goal:** Confirm that everything required to create a Brain is in place before touching any tooling.

**Inputs:**
- A machine with Python 3.11 or later
- Git installed and configured (`git config --global user.name` must return a value)
- A text editor
- A named Global Brain Steward: the person accountable for the Brain's quality and governance
- A list of planned domains (the topic areas the Brain will cover — e.g. company, people, products, technology)
- At least one named Domain Steward per planned domain (can be the same person as Global Steward initially)
- A rough sense of which people in the organization will be interviewed first

**Steps:**
1. Confirm Python version: `python3 --version` — must be ≥ 3.11
2. Confirm Git: `git --version` — must return a version string
3. Confirm Git identity: `git config user.name && git config user.email`
4. Write down the Brain's name (e.g. `acme-brain`) — this becomes the directory name and slug. Use lowercase kebab-case. It cannot be changed after the first commit.
5. Write down the Global Brain Steward's full name, role, and contact email.
6. List planned domains. Minimum viable: `company`, `people`, `products`, `technology`. Recommended additions: `strategy`, `operations`, `risks`.

**Outputs:** Nothing on disk yet. Just confirmed prerequisites.

**Exit criteria:**
- [ ] Python ≥ 3.11 confirmed
- [ ] Git installed and identity configured
- [ ] Brain name chosen
- [ ] Global Brain Steward named
- [ ] Domain list written down

**Common failures:**
- *Python 3.10 or earlier installed:* OBA uses Pydantic v2 which requires 3.11+. Use `pyenv` or `conda` to install 3.11 without replacing the system Python.
- *Git user identity not set:* Every KO commit is attributed to a committer. Run `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`.
- *No steward identified:* A Brain without a named steward is a governance violation from day one. If no one can commit to stewardship, stop here and resolve that before creating the Brain.

---

## Step 1: Install the Reference Implementation

**Goal:** Install `oba-ri` and confirm it is functional.

**Inputs:** Python 3.11+ environment (use a virtualenv)

**Steps:**
1. Create and activate a virtual environment:
   ```
   python3 -m venv .venv
   source .venv/bin/activate   # macOS/Linux
   .venv\Scripts\activate      # Windows
   ```
2. Install the reference implementation:
   ```
   pip install oba-ri
   ```
3. Verify the CLI is available:
   ```
   oba --version
   ```
4. Run the system check:
   ```
   oba doctor
   ```

**Outputs:** `oba` CLI available in PATH; `oba doctor` output showing pass/fail per check.

**Exit criteria:**
- [ ] `oba --version` returns a version string
- [ ] `oba doctor` exits 0 with all checks PASS

**Common failures:**
- *`oba: command not found` after install:* The virtualenv is not activated, or the pip install target is not on PATH. Reactivate the virtualenv.
- *`oba doctor` reports Git not found:* Git is not installed or not on PATH. Install Git and ensure `git --version` works from the same terminal session.
- *Dependency conflict:* Use a fresh virtualenv. `oba-ri` requires Pydantic ≥2.0, ruamel.yaml ≥0.18, GitPython ≥3.1, click ≥8.0, structlog ≥24.0.

---

## Step 2: Initialize the Brain

**Goal:** Create the full OBS-001 directory structure for the new Brain.

**Inputs:** Chosen Brain name (kebab-case slug)

**Steps:**
1. Navigate to the parent directory where the Brain directory will be created.
2. Run:
   ```
   oba init acme-brain
   ```
   Replace `acme-brain` with your Brain name.
3. Review the created structure:
   ```
   acme-brain/
   ├── brain.manifest.yaml       # Brain identity and configuration
   ├── .gitignore
   ├── _governance/              # Steward, domain, authority, agent config
   ├── _workspace/               # Candidate KO staging area (NOT the Brain)
   │   ├── _pending/
   │   ├── _rejected/
   │   └── _deferred/
   ├── _index/                   # KO type indexes
   ├── _raw/                     # Raw transcripts and source documents
   └── _extensions/              # Custom extensions
   ```
4. Verify the structure passes the fast check:
   ```
   cd acme-brain
   oba verify --level=fast
   ```

**Outputs:** Brain directory tree created; `oba verify --level=fast` exits 0.

**Exit criteria:**
- [ ] Brain directory exists with correct OBS-001 structure
- [ ] `oba verify --level=fast` exits 0

**Common failures:**
- *Target directory already exists and is non-empty:* `oba init` will refuse to overwrite. Either choose a different name or delete the existing directory after confirming it contains nothing important.
- *`oba verify` reports missing `_governance/` files:* `oba init` creates the directory but some governance files may have placeholder content. This is expected — you fill them in Steps 3 and 4.

---

## Step 3: Configure brain.manifest.yaml

**Goal:** Give the Brain its permanent identity and steward assignment.

**Inputs:** Brain name, UUID4 (generated), steward details, domain list

**Steps:**
1. Open `brain.manifest.yaml` in your editor.
2. Fill in every `[REQUIRED]` field:
   - `brain_id`: Use the format `{slug}#{uuid4}`. Example: `acme-brain#f47ac10b-58cc-4372-a567-0e02b2c3d479`. Generate a UUID4 at any online generator or with `python3 -c "import uuid; print(uuid.uuid4())"`. **This value is immutable after the first git commit.**
   - `name`: Human-readable name. Example: `"Acme Corp Organizational Brain"`.
   - `description`: One or two sentences describing what this Brain covers and for which organization.
   - `steward.name`, `steward.role`, `steward.contact`: Global Brain Steward identity.
   - `domains`: List of domain slugs matching what you planned in Step 0.
3. Set `conformance_level` to `"core"` for a new Brain.
4. Set `federation.enabled` to `false` unless you are connecting to another Brain on day one (you are not).
5. Save the file.
6. Run `oba verify --level=fast` again to confirm the manifest is valid.

**Outputs:** `brain.manifest.yaml` with no null required fields.

**Exit criteria:**
- [ ] `brain_id` is set and unique (contains a UUID4)
- [ ] `name`, `description`, `steward.*`, `domains` are all populated
- [ ] `oba verify --level=fast` exits 0

**Common failures:**
- *Choosing a brain_id that will need to change:* The slug portion can be descriptive, but the UUID suffix is what makes it globally unique. Use a real UUID4, not a placeholder like `0000-0000-...`.
- *Listing domains in the manifest but not creating directories for them:* The manifest and the physical directory tree must match. Step 5 creates the directories; make sure your domain list here is the same list you use in Step 5.

---

## Step 4: Configure Governance

**Goal:** Establish the four governance files that control who owns what and who can write what.

**Inputs:** Steward names and roles, domain list, role definitions, agent descriptions

**Steps:**
1. **`_governance/steward.yaml`** — Set `global_steward` with name, role, contact, appointed_at. Add a `domain_stewards` entry for each domain, each with a named steward and appointment date. Initially all domains can map to the Global Brain Steward.

2. **`_governance/domain-registry.yaml`** — For each domain, set: `description` (one sentence), `steward` (name), `status: active`, `phase: 1`, `ko_target` (target KO count — estimate: start with 20-50 per domain), `priority` (1 = highest).

3. **`_governance/authority-registry.yaml`** — Define the roles that will produce KOs for this Brain. For each role: `title`, `authority_score` (0.0–1.0 — CEO/CTO: 1.0; leads: 0.85; engineers: 0.75; agents: 0.50), `domains` they have authority over. The trust formula is: `trust = authority × evidence_quality × freshness × consistency`.

4. **`_governance/agent-registry.yaml`** — Register each agent that will interact with the Brain. For every agent: `name`, `type`, `model`, `reads` (list of domain + KO type pairs), `writes` (list with `gate: write-gate-required`), and crucially `decides: []` — this field must always be empty. Agents inform; humans decide.

5. Run `oba verify --level=fast` after completing all four files.

**Outputs:** Four governance files with no `[REQUIRED]` placeholders remaining.

**Exit criteria:**
- [ ] All four governance files complete with no null required fields
- [ ] Every domain in domain-registry.yaml has a named steward
- [ ] Every agent in agent-registry.yaml has `decides: []`
- [ ] `oba verify --level=fast` exits 0

**Common failures:**
- *Leaving `ko_target: null`:* The target is an estimate used for health score calculation. Any reasonable number (20, 50, 100) is better than null. You can revise it later.
- *Setting `decides` to anything other than `[]` for an agent:* This is an OBA invariant. Agents never hold decision authority. If you find yourself wanting to give an agent a `decides` entry, that is a governance design problem to resolve before the Brain goes live.
- *Forgetting to register the knowledge-engineer agent:* The Claude Code session conducting interviews and writing KOs is itself an agent and must be registered with boundaries defined.

---

## Step 5: Create Domain Directories

**Goal:** Create the physical directory tree for each registered domain.

**Inputs:** Domain list from domain-registry.yaml

**Steps:**
1. For each domain, either use the CLI:
   ```
   oba domain add company --description "Company identity, legal entity, ownership"
   oba domain add people --description "Employees, roles, responsibilities"
   # ... repeat for each domain
   ```
   Or create manually:
   ```
   mkdir -p company/{entity,claim,relationship,evidence,inference}
   mkdir -p people/{entity,claim,relationship,evidence,inference}
   # ... repeat for each domain
   ```
2. Confirm all directories exist:
   ```
   oba domain list
   ```
3. Run `oba verify --level=fast`.

**Outputs:** Each domain has five subdirectories: `entity/`, `claim/`, `relationship/`, `evidence/`, `inference/`.

**Exit criteria:**
- [ ] `oba domain list` shows all planned domains with status `active`
- [ ] Every domain directory has all five KO-type subdirectories
- [ ] `oba verify --level=fast` exits 0

**Common failures:**
- *Creating domain directories without registering them in domain-registry.yaml:* The manifest and registry are the source of truth; unregistered domain directories are invisible to the system. Always register before or after creating.
- *Using spaces or uppercase in domain names:* Domain names must be lowercase kebab-case (`technical-debt` not `Technical Debt`).

---

## Step 6: Initial Git Commit

**Goal:** Establish the audit trail baseline. Every KO committed afterward builds on this commit.

**Inputs:** Fully configured Brain directory

**Steps:**
1. Confirm you are in the Brain directory.
2. Initialize git if not already done (oba init does this, but confirm):
   ```
   git status
   ```
3. Stage all files:
   ```
   git add brain.manifest.yaml _governance/ _index/ _workspace/.gitkeep _raw/.gitkeep _extensions/.gitkeep
   git add */  # domain directories
   ```
4. Commit:
   ```
   git commit -m "Bootstrap OBA Brain — OBS-001 compliant

   Brain: {brain_id}
   Steward: {steward_name}
   Domains: {domain_list}
   OBA: v1.0-patch1, OBS: v1.0"
   ```
5. Verify the commit is clean:
   ```
   oba verify --level=fast
   ```

**Outputs:** One git commit; the Brain's audit trail begins.

**Exit criteria:**
- [ ] `git log --oneline` shows exactly one commit
- [ ] `oba verify --level=fast` exits 0 after the commit

**Common failures:**
- *Committing before governance files are complete:* The bootstrap commit should represent a fully configured Brain, not a partial one. Complete Steps 3–5 before committing.
- *Not committing at all:* Some teams skip the bootstrap commit thinking they'll do one big commit later. This is wrong — the git history is the audit trail. Start it now.

---

## Step 7: Run Stage 0 — Public Knowledge Harvest

**Goal:** Before any interview, have the agent gather all publicly available information and produce a Draft Profile.

**Inputs:** The role being interviewed, network access

**Steps:**
1. Run the harvest for the first interview role:
   ```
   oba interview harvest \
     --role cto \
     --scope "technology,products,people" \
     --output _workspace/_pending/batch-$(date +%Y%m%d)-001/
   ```
2. The agent searches: official website, LinkedIn, App Store/Google Play, GitHub, press releases, job postings, API documentation, help center.
3. Review the generated `draft-profile.md` in the batch directory. Read it fully.
4. Review the `harvest-log.yaml` — confirm all P1 sources were searched.
5. Read the `pre-interview-briefing.md` — this is what you bring into the interview room.

**Outputs:** `draft-profile.md`, `harvest-log.yaml`, `pre-interview-briefing.md` in `_workspace/_pending/batch-{date}-001/`.

**Exit criteria:**
- [ ] Draft Profile document exists and is non-empty
- [ ] All P1 sources logged in harvest-log.yaml (as either searched-and-yielded or searched-and-empty)
- [ ] Pre-Interview Briefing delivered to interviewer before interview begins

**Common failures:**
- *Skipping Stage 0 and going straight to the interview:* This is a pipeline violation. The interview model depends on the Draft Profile. Without it, the interviewer is collecting facts the machine could have found, wasting the interviewee's time on non-intelligence questions.
- *Stage 0 returns nothing useful:* For small or private organizations, public sources may be sparse. This is fine — the harvest log will show what was searched. A thin Draft Profile means the interview is more important, not less.
- *Treating the Draft Profile as authoritative:* Public sources can be stale, incomplete, or wrong. The Draft Profile is a hypothesis to validate, not a record to accept.

---

## Step 8: Conduct the Interview

**Goal:** Extract organizational intelligence that cannot be obtained from public sources.

**Inputs:** Draft Profile, Pre-Interview Briefing, scheduled interview with the right person

**Steps:**
1. Open the Pre-Interview Briefing. This is your guide for the session.
2. Begin every interview with the four universal validation questions — present the Draft Profile and ask:
   - **Correctness:** "I found the following. What here is factually correct as of today?"
   - **Outdated:** "What here was true in the past but is no longer accurate?"
   - **Confidential:** "What here is correct but should not be stored in the Brain?"
   - **Missing:** "What important information did I not find that you would add?"
3. After Draft Profile validation, move to gap-filling questions — topics the harvest could not cover.
4. Record the session (with consent). Take notes on anything the recording may miss (facial expressions indicating uncertainty, sidebar conversations).
5. After the session, store the transcript in `_raw/`:
   ```
   _raw/
   └── int-{YYYYMMDD}-{role-slug}-001/
       ├── transcript.md
       ├── recording.mp4        (or .mp3)
       └── acquisition-log.yaml
   ```
6. Complete `acquisition-log.yaml`: participant, duration, topics covered, quality notes, interviewer observations.

**Outputs:** Transcript in `_raw/`; acquisition log complete; git commit of `_raw/` directory.

**Exit criteria:**
- [ ] Transcript file exists and is readable
- [ ] `acquisition-log.yaml` has no null required fields
- [ ] `_raw/` session directory committed to git

**Common failures:**
- *Recording failure discovered after the session:* Always check recording is running within the first 2 minutes. If it fails, document everything from memory in the transcript file immediately after the session — memory degrades fast.
- *Interviewee validates Draft Profile uncritically:* Some interviewees will agree with everything to be agreeable. Ask for specific corrections or additions. "What would you add that isn't here?" is more productive than "Is this all correct?"
- *Scope drift:* Interview covers valuable territory outside the planned domain scope. Capture it — but tag it clearly so the extraction agent knows which domain it belongs to. Scope drift is not a failure if it is documented.

---

## Step 9: Extract Candidate KOs

**Goal:** Convert the transcript into structured Candidate KOs ready for steward review.

**Inputs:** Transcript in `_raw/`, Draft Profile from Stage 0

**Steps:**
1. Run extraction:
   ```
   oba populate extract \
     --transcript _raw/int-{YYYYMMDD}-{role}-001/ \
     --draft-profile _workspace/_pending/batch-{date}-001/draft-profile.md \
     --output _workspace/_pending/batch-{date}-001/ \
     --batch-id batch-{date}-001
   ```
2. The agent produces one `.cko.yaml` file per Candidate KO. Each file contains:
   - The proposed KO (full schema)
   - Extraction rationale
   - Transcript reference (timestamp or section)
   - Confidence score breakdown
   - Similar KOs found in the existing Brain
   - Duplicate probability (0.0–1.0)
   - Suggested steward action
3. Review the extraction summary: `oba workspace stats --batch batch-{date}-001`

**Outputs:** `.cko.yaml` files in `_workspace/_pending/batch-{date}-001/`.

**Exit criteria:**
- [ ] At least one `.cko.yaml` per domain-area covered in the interview
- [ ] Every candidate has non-null `rationale` and `evidence`
- [ ] Every candidate has a `transcript_ref` pointing to the source in the recording/transcript

**Common failures:**
- *Extraction produces no candidates for a domain that was clearly covered:* The extraction agent may have been too conservative. Re-run with `--verbose` to see what it processed. Alternatively, manually propose candidates for that domain.
- *Duplicate probability is high (>0.7) for many candidates:* This means the Brain already has related KOs. The steward review will handle merges, but high duplicate rates indicate either good coverage already or over-broad candidate generation.

---

## Step 10: Steward Review in Workspace

**Goal:** A human steward reviews every candidate KO and makes an explicit decision before anything enters the Brain.

**Inputs:** `.cko.yaml` files in `_workspace/_pending/batch-{date}-001/`

**Steps:**
1. Launch the interactive review session:
   ```
   oba workspace review --batch batch-{date}-001
   ```
2. For each candidate, the TUI presents: the proposed KO, the evidence, similar Brain KOs, duplicate probability. The steward chooses one action:
   - **a** — Approve: candidate becomes a committed KO via Write Gate
   - **r** — Reject: archive to `_rejected/`; reason is mandatory
   - **m** — Merge: merge into existing KO; specify target ko_id
   - **s** — Split: split into two candidates; each enters workspace separately
   - **e** — Edit: modify the proposed KO fields before approving
   - **d** — Defer: move to `_deferred/` for future review
3. For every rejection, write a specific reason. "Not relevant" is not a valid reason. "This claim is covered by `claim-{existing-id}` with higher confidence" is a valid reason.
4. After completing the batch, confirm zero pending candidates:
   ```
   oba workspace list --batch batch-{date}-001 --status pending
   ```
   This must return an empty list.

**Outputs:** All candidates have a decision; approved KOs have been written to domain paths (by the `approve` action triggering Write Gate); rejected candidates are in `_rejected/`.

**Exit criteria:**
- [ ] `oba workspace list --status pending` returns empty
- [ ] All rejections have non-empty `steward.notes`
- [ ] `oba workspace stats` shows approval rate, rejection rate

**Common failures:**
- *Bulk-approving without reading:* Defeats the purpose of the workspace. The workspace exists precisely to prevent the steward from becoming a rubber stamp. Read each candidate. If the queue is too large to review carefully, review fewer per session — not faster.
- *Forgetting to write rejection reasons:* The `_rejected/` archive is negative knowledge. Future agents and stewards will consult it. "This was rejected but we don't know why" is as bad as no rejection archive.
- *Steward defers everything they're uncertain about:* Deferral is for genuinely time-sensitive decisions. If a candidate is deferred, set a calendar reminder to revisit it within 14 days. A `_deferred/` directory that never empties is a governance failure.

---

## Step 11: Commit Approved KOs

**Goal:** Permanently record approved KOs in the Brain with a meaningful git commit.

**Inputs:** Approved KOs in domain paths (moved there by the `approve` action)

**Steps:**
1. Confirm KOs are in the correct domain paths:
   ```
   find . -name "*.ko.yaml" -not -path "./_workspace/*"
   ```
2. Verify the Brain is clean:
   ```
   oba verify --level=full
   ```
   Fix any violations before committing.
3. Update the indexes (this may happen automatically via `approve`, but confirm):
   ```
   oba stats
   ```
4. Commit:
   ```
   git add -A
   git commit -m "KO batch-{date}-001: {role} interview — {n} KOs, {r} relationships

   Domains: {list}
   Source: int-{date}-{role}-001
   Steward: {steward_name}"
   ```

**Outputs:** Git commit containing new `.ko.yaml` files; updated indexes; updated CONFORMANCE.md.

**Exit criteria:**
- [ ] `git log --oneline` shows the new commit
- [ ] `oba verify --level=full` exits 0
- [ ] `oba stats` shows updated KO and relationship counts

**Common failures:**
- *Committing `.cko.yaml` files from the workspace into domain paths:* The `approve` action moves the file and converts it to `.ko.yaml`. If you find `.cko.yaml` outside `_workspace/`, something went wrong — `oba verify --level=full` will catch this.
- *Vague commit messages:* The commit message is part of the audit trail. "Added KOs" is not acceptable. Include the batch ID, interview reference, steward name, and domain list.

---

## Step 12: Verify and Health Check

**Goal:** Confirm the Brain is healthy after the new KOs are committed.

**Inputs:** Committed Brain with new KOs

**Steps:**
1. Run full verification:
   ```
   oba verify --level=full
   ```
2. If running a week-end or milestone check, run deep verification:
   ```
   oba verify --level=deep
   ```
3. Update the health log:
   ```
   oba health --update
   ```
   This appends a row to `_governance/health-log.md` with current metrics.
4. Commit the health log update:
   ```
   git add _governance/health-log.md
   git commit -m "Health log: after batch-{date}-001"
   ```

**Outputs:** `oba verify --level=full` exits 0; health-log.md updated with current metrics.

**Exit criteria:**
- [ ] `oba verify --level=full` exits 0
- [ ] Health log entry committed

**Common failures:**
- *Verify reports orphaned relationships:* A relationship references a KO that does not exist. Either the target KO was rejected in the workspace (fix: remove the relationship), or the target KO is in a future batch (fix: defer the relationship until that KO is committed).
- *Skipping the health check after small batches:* Health trends matter more than point-in-time scores. Log every batch, even if small, to build the trend.

---

## Step 13: Repeat

Return to Step 7 for the next interview. The Brain grows one interview at a time.

After each full interview cycle (Steps 7–12), the Brain is slightly more intelligent. After 5–8 interviews across the core domains, it reaches the Operational threshold.

---

## Appendix A: When Is the Brain Operational?

The Brain transitions from Population to Operational when ALL of the following are true:

| Criterion | Target |
|-----------|--------|
| Committed KOs | ≥ 100 |
| Committed relationships | ≥ 50 |
| Domains with ≥ 10 KOs | ≥ 5 |
| `oba verify --level=deep` | exits 0 |
| Standard test questions answered correctly | ≥ 10 / 20 |
| Health score | ≥ 70 / 100 |
| Open P1 disputes | 0 |

Run `oba health` to check current metrics against these thresholds.

---

## Appendix B: Common Setup Mistakes

**1. Treating the Brain directory as a project folder.**
The Brain is not a document store. Do not put meeting notes, code, or PDFs in domain directories. Raw artifacts go in `_raw/`. Processed knowledge goes in `.ko.yaml` files. Everything else is outside the Brain.

**2. Skipping governance files and going straight to population.**
A Brain without a named steward, without domain registry, and without authority scores cannot calculate trust scores. Trust scores are what make retrieved knowledge useful. Set up governance before the first KO.

**3. Writing KOs directly to domain paths without using the workspace.**
`oba verify --level=deep` will flag `.ko.yaml` files that were not produced by the Write Gate (missing `_obs.committed_at_utc`, missing content hash). The workspace + Write Gate is the only valid path to committed KOs.

**4. Using the same `brain_id` for a test Brain and the production Brain.**
`brain_id` must be globally unique across all OBA Brains. Generate a real UUID4 for every Brain, including test Brains. If you copy the template, replace the UUID before the first commit.

**5. Not committing after each batch.**
The git history IS the audit trail. If you accumulate 200 KOs in uncommitted files and then commit them all at once, you lose the per-batch provenance. Commit after every review batch.

**6. Rejecting without reasoning.**
The `_rejected/` archive is checked by future extraction agents before proposing candidates. A rejection with no reason cannot prevent the same wrong information from being re-proposed in the next harvest. Write the reason. One sentence is enough.

**7. Running interviews without completing Stage 0.**
The value of Stage 0 is not the public data itself — it is the shift in what the interview covers. An interview without a Draft Profile collects facts. An interview with a Draft Profile extracts intelligence. Do not skip it even when you think you already know what the interviewee will say.

**8. Assigning authority_score: 1.0 to every role.**
If everyone has maximum authority, the trust formula becomes meaningless. Authority scores should reflect genuine organizational hierarchy and domain expertise. The CEO has maximum authority over company strategy. The same CEO should have lower authority (0.5–0.6) over, say, database architecture decisions, where the DBA or backend lead has higher authority.

---

*Bootstrap-an-OBA-Brain.md — OBA v1.0-patch1 · OBS-001 v1.0*
