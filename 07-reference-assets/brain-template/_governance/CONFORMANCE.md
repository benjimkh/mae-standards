# Brain Conformance Record — OBS-001 v1.0

brain_id: "[REQUIRED]"
oba_version: "1.0-patch1"
obs_version: "1.0"
conformance_level: "core"
last_updated: "[REQUIRED] YYYY-MM-DD"
assessed_by: "[REQUIRED] Full Name"

## OBS-001 Structure Requirements

| Requirement | Status | Notes |
|-------------|--------|-------|
| brain.manifest.yaml present at Brain root | pending | |
| brain_id follows slug#UUID4 format | pending | |
| _governance/ directory present | pending | |
| _governance/steward.yaml present and complete | pending | |
| _governance/domain-registry.yaml present and complete | pending | |
| _governance/authority-registry.yaml present and complete | pending | |
| _governance/agent-registry.yaml present and complete | pending | |
| _governance/health-log.md present | pending | |
| _governance/dispute-log.md present | pending | |
| _raw/ directory present | pending | |
| _index/ directory present | pending | |
| _workspace/ directory present | pending | |
| _workspace/_pending/ present | pending | |
| _workspace/_rejected/ present | pending | |
| _workspace/_deferred/ present | pending | |
| Domain directories match domain-registry.yaml | pending | |
| Each domain has entity/, claim/, relationship/, evidence/, inference/ subdirs | pending | |
| KO files use .ko.yaml extension | pending | |
| Candidate KO files use .cko.yaml extension | pending | |
| No .cko.yaml files outside _workspace/ | pending | |
| No .ko.yaml files inside _workspace/ | pending | |
| KoId follows {ko_type}-{slug}-{YYYYMMDD}-{seq} format | pending | |
| All KOs have _obs block with committed_at_utc and source_ref | pending | |
| Content hash present on committed KOs | pending | |
| Write Gate enforced (no direct Brain writes bypassing gate) | pending | |
| Git repository initialized with at least one commit | pending | |
| All KO commits traceable in git log | pending | |
| All four governance files have no [REQUIRED] placeholders | pending | |

## Phase 1 Population Status

KOs committed: 0
Relationships committed: 0
Domains active: 0
Population started: —

## Notes

Update this file after each `oba verify` run. Change `pending` to `implemented` when the
requirement is met structurally, and `tested` when it has been verified by `oba test-conformance`.
