# OBA Brain Template

This is the canonical empty OBA Brain — OBS-001 v1.0 compliant. Copy this directory to start any new organizational Brain.

## How to Use

1. Copy this directory: `cp -r brain-template my-org-brain`
2. Initialize git: `cd my-org-brain && git init && git add -A && git commit -m "Bootstrap Brain"`
3. Fill in all `[REQUIRED]` placeholders (start with `brain.manifest.yaml`, then governance files)
4. Run: `oba verify --level=fast`

## What to Fill In First

1. `brain.manifest.yaml` — Brain identity, steward, domains. **`brain_id` is immutable after first commit.**
2. `_governance/steward.yaml` — Global steward and domain steward assignments
3. `_governance/domain-registry.yaml` — Domain descriptions, KO targets, priorities
4. `_governance/authority-registry.yaml` — Role authority scores
5. `_governance/agent-registry.yaml` — Agent boundaries

## Directory Structure

| Path | Purpose |
|------|---------|
| `brain.manifest.yaml` | Brain identity, steward, version, domain list |
| `_governance/` | Steward assignments, domain registry, authority registry, agent registry, health log, dispute log |
| `_workspace/` | Candidate KO staging area — proposed KOs awaiting steward review |
| `_index/` | KO type indexes — auto-updated by `oba commit` |
| `_raw/` | Interview transcripts, source documents, harvest logs |
| `_extensions/` | Organization-specific extensions to OBA (optional) |
| `{domain}/` | Knowledge Objects organized by domain and KO type |

## Prerequisites

- Python 3.11+
- Git
- `pip install oba-ri`

## First Command

```bash
oba verify --level=fast
```

A clean template exits 0. If it does not, check that all `[REQUIRED]` fields are filled.
