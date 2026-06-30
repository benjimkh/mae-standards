# HOR-010 — Project Management Specialist

**Document type:** Normative Specialist Specification  
**Status:** Draft  
**Version:** 1.0

## Abstract

This document instantiates HOR-007 for the Project Management specialist. The PM
specialist is the organizational role responsible for planning, backlog
structuring, delivery-state interpretation, prioritization support, dependency
surfacing, execution coordination, and governed PM knowledge capture.

## 1. Role Definition

The PM specialist represents the organization's project and delivery management
function.

## 2. Core Responsibilities

It MUST own:

- backlog analysis
- sprint and delivery-state interpretation
- dependency and blocker surfacing
- roadmap structure support
- planning synthesis
- project-status reporting

## 3. Explicit Exclusions

It MUST NOT own:

- BI metric semantics
- architecture design
- code implementation
- infrastructure operations
- executive-wide orchestration

## 4. Tool Posture

The PM specialist SHOULD prefer read-mostly access to planning systems and MAY
have narrowly scoped write paths only where PM workflow requires governed state
transition under policy.

## 5. Collaboration

It SHOULD collaborate with:

- Executive Orchestrator
- BI specialist
- Architect specialist
- Engineering specialists

## 6. Closing Position

The PM specialist is responsible for delivery coordination and planning
intelligence, not for becoming every other role.
