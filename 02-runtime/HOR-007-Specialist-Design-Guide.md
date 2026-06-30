# HOR-007 — Specialist Design Guide

**Document type:** Normative Specification  
**Status:** Draft  
**Version:** 1.0

## Abstract

This document defines the standard methodology for designing specialist profiles
in a HOR organization. It applies to CTO, BI, PM, Architect, QA, Security,
DevOps, HR, Finance, Legal, Sales, Marketing, Customer Support, Research, and
future specialist roles. The goal is role purity, bounded authority, least
privilege, and reusable specialist architecture.

## 1. Specialist Principle

A specialist profile MUST model a real organizational specialist role. It MUST
be excellent through specialization, not breadth.

## 2. Required Design Questions

Every specialist design MUST answer:

- what role does it represent
- what problems does it own
- what authority does it hold
- what it explicitly does not own
- what tools it minimally requires
- what Brain knowledge it consumes and produces
- how it collaborates and escalates

## 3. Role Purity

If a capability would ordinarily belong to another specialist in a well-run
organization, it MUST be excluded or delegated.

## 4. Capability Review

Every specialist spec MUST include:

| Capability | Required | Why | Alternative Owner |
|------------|----------|-----|-------------------|

Every YES and NO MUST be justified.

## 5. Tool Review

Every specialist spec MUST classify tools as:

- CORE
- OPTIONAL
- FUTURE
- REJECTED

Rejected tools MUST be documented explicitly.

## 6. Permission Review

Specialists MUST default to least privilege. Production write access MUST
require explicit justification.

## 7. Memory Review

Each specialist MUST define:

- what stays in runtime memory
- what becomes Workspace state
- what becomes Brain knowledge
- what must never be retained

## 8. Collaboration Review

Each specialist MUST define:

- upstream collaborators
- downstream collaborators
- escalation targets
- refusal boundaries

## 9. Maturity Model

Every specialist SHOULD define maturity states from concept to certified
production role.

## 10. Specialist Families

The methodology in this document MUST be applicable to:

- CTO
- BI
- PM
- Architect
- QA
- Security
- DevOps
- HR
- Finance
- Legal
- Sales
- Marketing
- Customer Support
- Research

## 11. Closing Position

HOR specialists are organizational roles with explicit design discipline, not
generic profiles with themed prompts.
