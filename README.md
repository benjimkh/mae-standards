# Multi-Agent Ecosystem Standards

This repository is the canonical standards repository for the multi-agent ecosystem.

It consolidates the frozen architecture and standards work that was previously split across `OBA/`, `HOR/`, `AOS/`, and reference specialist documents.

The purpose of this repository is to provide one authoritative place for:

- organizational knowledge standards
- runtime standards
- operating system standards
- reference specialist standards
- implementation architecture baselines
- templates and reference assets

## Single Rule

All future work in the ecosystem MUST build on existing standards instead of inventing parallel abstractions.

In practical terms:

- OBA defines organizational knowledge
- OBS defines storage expectations
- RI defines the reference implementation baseline
- HOR defines runtime behavior for cooperating specialists
- AOS defines enterprise orchestration
- specialist documents instantiate HOR rather than redesigning it

If a new document conflicts with an existing standard, the conflict MUST be resolved explicitly through a standards change rather than by silent divergence.

## Repository Structure

- `01-core/`
  Core standards for OBA, OBS, RI, CLI, and ecosystem roadmap.
- `02-runtime/`
  Hermes Organization Runtime standards.
- `03-operating-system/`
  Enterprise orchestration standards.
- `04-specialists/`
  Reference specialist standards and specialist-specific baselines.
- `05-guides/`
  Practical guides, lifecycle docs, and onboarding material.
- `06-research/`
  historical research, reviews, gaps, and correction records.
- `07-reference-assets/`
  templates and assets used by implementations and conformance work.

## Scope

This repository is for standards and reference architecture.

It is not the production implementation repository.

Implementation code such as `oba-ri` SHOULD live in its own dedicated engineering repository, while this repository remains the normative source for the standards that implementation must satisfy.

## Document Status

The documents copied here are treated as frozen baselines unless implementation exposes a real defect.

Changes SHOULD be additive, traceable, and RFC-style.
