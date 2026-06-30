# Contributing

## Purpose

This repository stores normative standards for the multi-agent ecosystem.

Contributors MUST treat documents here as standards artifacts, not casual notes.

## Rules

- Changes MUST preserve consistency across OBA, OBS, RI, HOR, AOS, and specialist documents.
- New abstractions MUST NOT duplicate concepts already owned by an existing standard.
- Breaking semantic changes MUST be introduced through an explicit standards revision document.
- Editorial cleanup is allowed, but it MUST NOT silently change meaning.
- Implementation convenience is not a valid reason to weaken a standard.

## Workflow

1. Identify the owning standard section.
2. Document the defect, ambiguity, or extension clearly.
3. Update the relevant standard files.
4. Update `INDEX.md` if new canonical documents are added.
5. Preserve RFC-style tone and normative language where applicable.

## Repository Boundary

Implementation code SHOULD be developed in dedicated repos such as `oba-ri`.

This standards repo defines what those implementations must satisfy.
