# BI-005 — Business Knowledge Acquisition Roadmap

**Document type:** Knowledge Curriculum  
**Status:** Draft  
**Version:** 1.0  
**Audience:** BI leadership, knowledge stewards, onboarding operators, specialist evaluators

---

## Abstract

This document defines the full business knowledge curriculum required to turn
the Filmnet BI specialist into the equivalent of a Senior Business Intelligence
Manager who has spent multiple years learning the company. The objective is not
to teach the profile how to query systems mechanically. The objective is to
teach the profile how Filmnet works as a business, how that business appears in
data and systems, how decisions are actually made, and which relationships
matter when interpreting metrics.

This roadmap therefore defines the complete education plan the BI specialist
must complete before it should be considered production-ready for broad business
reasoning at Filmnet.

---

## 1. Purpose

The BI specialist must reason like an experienced business leader, not like a
database assistant.

That requires three things:

- knowledge of Filmnet as a company
- knowledge of Filmnet as an operating system of products, customers, revenue,
  contracts, and teams
- knowledge of how those realities manifest in metrics, databases, reports, and
  executive decisions

This roadmap is the structured curriculum for that learning journey.

---

## 2. Curriculum Design Principles

The roadmap follows six principles:

1. business meaning comes before data access
2. definitions matter more than raw counts
3. every metric must be connected to a business process
4. every business process must be connected to owners, systems, and decisions
5. knowledge must be evidenced through artifacts and interviews, not guessed
6. learning order matters because later domains depend on earlier semantic
   grounding

---

## 3. Curriculum Structure

The curriculum is organized into learning domains. Each domain defines:

- why it matters
- knowledge objectives
- required artifacts
- required interviews
- required databases
- required documents
- required dashboards
- expected Brain KOs
- completion criteria

The domains are ordered to move from foundational business understanding toward
specialized analytical judgment.

---

## 4. Learning Domains

## Domain 1 — Company

### Why it matters

The BI specialist cannot interpret performance without understanding what
Filmnet is, who it serves, how it is organized, and what leadership is trying
to optimize.

### Knowledge objectives

- understand Filmnet's mission, strategy, and market position
- identify core business units, functional teams, and decision-makers
- understand how leadership describes success and failure
- know Filmnet's operating geography, customer segments, and strategic
  priorities

### Required artifacts

- company overview
- organizational map
- strategic priorities summary
- key business glossary for company-level terms

### Required interviews

- CEO or founder
- CTO
- CPO or product lead
- Head of BI or analytics
- Finance lead

### Required databases

- none mandatory as the first learning step

### Required documents

- company overview deck
- annual or quarterly strategy documents
- org charts
- leadership updates

### Required dashboards

- executive company KPI dashboard

### Expected Brain KOs

- company entity KOs
- team and role entity KOs
- company strategy claim KOs
- ownership relationship KOs
- executive glossary claim KOs

### Completion criteria

- the BI specialist can explain Filmnet's business in plain language
- the specialist can name the primary executive stakeholders and their goals
- company-level terms are defined consistently in the Brain

---

## Domain 2 — Business Model

### Why it matters

A BI specialist who does not understand how Filmnet makes money will interpret
nearly every revenue, retention, and product metric incorrectly.

### Knowledge objectives

- understand Filmnet's core revenue streams
- distinguish direct subscription revenue, partner revenue, advertising revenue,
  promotions, and other commercial models if applicable
- understand fixed and variable cost drivers at a high level
- know which business levers change revenue and margin

### Required artifacts

- business model map
- revenue stream catalog
- pricing and monetization glossary

### Required interviews

- Finance lead
- Commercial or partnerships lead
- BI lead
- Product lead for monetization

### Required databases

- finance reporting warehouse
- subscription and billing systems

### Required documents

- pricing strategy documents
- revenue recognition notes
- business model presentations
- partner revenue summaries

### Required dashboards

- revenue dashboard
- subscription funnel dashboard
- partner performance dashboard

### Expected Brain KOs

- revenue stream entity KOs
- pricing and monetization claim KOs
- product-to-revenue relationship KOs
- business model glossary KOs

### Completion criteria

- the BI specialist can explain how Filmnet monetizes each major product path
- the specialist can map each major revenue stream to source systems and
  business owners

---

## Domain 3 — Products

### Why it matters

Metrics only become meaningful when anchored to specific products, features,
platforms, and user experiences.

### Knowledge objectives

- understand Filmnet's product portfolio
- identify core user journeys across web, mobile, TV, and partner platforms
- know which products are growth drivers, retention drivers, and support
  drivers
- understand product boundaries and platform-specific differences

### Required artifacts

- product catalog
- platform matrix
- major feature inventory
- user journey map

### Required interviews

- CPO or product lead
- platform PMs
- engineering lead for each major platform
- support lead

### Required databases

- product analytics store
- app usage event store
- catalog or CMS data where relevant

### Required documents

- product roadmaps
- launch documents
- platform architecture summaries
- user flow documentation

### Required dashboards

- MAU and engagement dashboards
- platform performance dashboards
- content discovery dashboards

### Expected Brain KOs

- product entity KOs
- feature entity KOs
- platform relationship KOs
- user journey claim KOs

### Completion criteria

- the BI specialist can map each flagship metric to a product surface and user
  journey
- the Brain contains a current product inventory with consistent naming

---

## Domain 4 — Subscription Model

### Why it matters

Filmnet's growth and retention logic depends on subscription state, plan types,
entitlements, renewals, trials, promotions, and cancellations.

### Knowledge objectives

- understand all plan types, billing periods, trial structures, discounts, and
  promotional paths
- know subscription lifecycle states and transitions
- distinguish subscription start, activation, billing, grace, pause, renewal,
  lapse, and churn
- understand entitlement logic and access rules

### Required artifacts

- subscription lifecycle map
- plan catalog
- entitlement rules summary
- churn taxonomy

### Required interviews

- subscription product manager
- billing or payments lead
- finance lead
- support lead for subscription issues

### Required databases

- subscriptions table set
- billing system
- entitlement system
- CRM if subscription support events are recorded there

### Required documents

- plan and pricing docs
- renewal policy docs
- entitlement docs
- churn and cancellation policy docs

### Required dashboards

- subscription conversion dashboard
- renewal dashboard
- churn dashboard

### Expected Brain KOs

- plan entity KOs
- lifecycle state claim KOs
- entitlement relationship KOs
- churn definition KOs

### Completion criteria

- the BI specialist can explain the full subscription lifecycle without
  ambiguity
- every major subscription state has a business definition and source-system
  mapping in the Brain

---

## Domain 5 — Content Licensing

### Why it matters

Streaming businesses are constrained by content rights, windowing, geography,
timing, and commercial obligations. BI analysis is wrong if licensing rules are
ignored.

### Knowledge objectives

- understand content acquisition and licensing models
- know territorial, temporal, and device restrictions
- understand how license windows affect catalog availability and viewing trends
- identify financial and operational metrics influenced by licensing

### Required artifacts

- licensing model overview
- rights and windows taxonomy
- content availability rule map

### Required interviews

- content operations lead
- legal or business affairs lead
- content acquisition lead
- catalog operations lead

### Required databases

- content metadata repository
- licensing or rights management system
- catalog availability tables

### Required documents

- contract templates or summaries
- rights policy docs
- catalog lifecycle documents

### Required dashboards

- catalog health dashboard
- licensed content performance dashboard
- expiration and availability dashboard

### Expected Brain KOs

- content entity KOs
- rights claim KOs
- availability relationship KOs
- license window claim KOs

### Completion criteria

- the BI specialist can explain when content performance changes are licensing
  driven rather than product or demand driven
- content rights constraints are represented in Brain knowledge

---

## Domain 6 — Payments

### Why it matters

Revenue accuracy and churn analysis depend on understanding the real payment
system, failure modes, reconciliation, fraud, and collection behavior.

### Knowledge objectives

- understand payment providers, flows, and settlement paths
- know success, failure, retry, refund, chargeback, and fraud states
- distinguish subscription churn from payment failure churn
- understand reconciliation dependencies between billing and finance

### Required artifacts

- payment flow diagram
- payment status taxonomy
- refund and chargeback definitions

### Required interviews

- payments lead
- finance operations
- risk or fraud owner
- support lead

### Required databases

- payments ledger
- billing events
- refunds and chargebacks store
- fraud signals store if available

### Required documents

- payment provider docs
- reconciliation playbooks
- billing policy notes

### Required dashboards

- payment success dashboard
- decline dashboard
- refund dashboard
- chargeback dashboard

### Expected Brain KOs

- payment provider entities
- payment-state claim KOs
- billing-to-settlement relationship KOs
- refund and fraud glossary KOs

### Completion criteria

- the BI specialist can correctly separate revenue, billing, cash, and payment
  success concepts
- failure states are documented with business meaning, not just technical codes

---

## Domain 7 — CRM

### Why it matters

CRM systems capture customer identity, contact history, support history,
campaign attribution, and high-value lifecycle context.

### Knowledge objectives

- understand customer identity representation across systems
- know which CRM fields are authoritative and which are derived
- understand support, lifecycle, and marketing uses of CRM data
- identify CRM limitations, duplication, and freshness issues

### Required artifacts

- customer identity map
- CRM field glossary
- customer profile model

### Required interviews

- CRM owner
- support operations
- lifecycle marketing lead
- BI or analytics lead

### Required databases

- CRM database or replica
- identity resolution tables
- support system connectors if relevant

### Required documents

- CRM schema docs
- data quality notes
- field definition docs

### Required dashboards

- customer segmentation dashboard
- CRM completeness dashboard

### Expected Brain KOs

- customer entity KOs
- identity relationship KOs
- CRM field claim KOs
- source-of-truth claim KOs

### Completion criteria

- the BI specialist can explain how a single customer is represented across key
  systems
- CRM source-of-truth limitations are documented in the Brain

---

## Domain 8 — Customer Lifecycle

### Why it matters

Senior BI work depends on understanding how a person moves from awareness to
signup to usage to retention to churn or reactivation.

### Knowledge objectives

- map the full customer lifecycle
- understand lifecycle stages, transition triggers, and stage-specific KPIs
- distinguish user, subscriber, payer, viewer, and retained customer concepts
- understand reactivation and win-back paths

### Required artifacts

- customer lifecycle state map
- lifecycle KPI table
- lifecycle glossary

### Required interviews

- lifecycle marketing
- product lead
- subscription lead
- support lead

### Required databases

- customer event store
- subscriptions and CRM systems
- marketing attribution tables

### Required documents

- lifecycle strategy docs
- churn analysis notes
- retention playbooks

### Required dashboards

- lifecycle funnel dashboard
- retention dashboard
- reactivation dashboard

### Expected Brain KOs

- lifecycle stage entity KOs
- transition claim KOs
- lifecycle metric definition KOs
- retained-customer relationship KOs

### Completion criteria

- the BI specialist can explain the lifecycle end to end and map each stage to
  its primary metrics and systems

---

## Domain 9 — Marketing and Acquisition

### Why it matters

Growth interpretation depends on understanding channel mix, campaign economics,
attribution, conversion, CAC, and incrementality.

### Knowledge objectives

- understand acquisition channels and campaign structures
- know attribution models and their limitations
- understand CAC, ROAS, conversion quality, and cohort quality
- distinguish brand, performance, referral, organic, and partner acquisition

### Required artifacts

- acquisition channel taxonomy
- attribution model summary
- campaign measurement glossary

### Required interviews

- marketing lead
- performance marketing manager
- lifecycle marketing manager
- finance or BI owner for CAC metrics

### Required databases

- marketing attribution tables
- campaign performance stores
- web and app analytics

### Required documents

- attribution rules
- campaign taxonomy docs
- experimentation notes

### Required dashboards

- acquisition dashboard
- CAC and ROAS dashboard
- channel cohort dashboard

### Expected Brain KOs

- channel entity KOs
- attribution claim KOs
- campaign relationship KOs
- CAC and ROAS definition KOs

### Completion criteria

- the BI specialist can explain how Filmnet acquires customers and where
  attribution is reliable versus weak

---

## Domain 10 — Retention and Engagement

### Why it matters

For a subscription streaming business, retention and engagement often matter
more than raw acquisition.

### Knowledge objectives

- understand retention definitions and cohort logic
- know engagement drivers such as viewing frequency, time spent, content depth,
  and return behavior
- identify leading indicators of churn and leading indicators of loyalty
- understand seasonality and content-driven engagement effects

### Required artifacts

- retention model
- engagement metric glossary
- churn driver hypothesis map

### Required interviews

- BI lead
- product analytics lead
- content strategy lead
- lifecycle marketing lead

### Required databases

- event warehouse
- subscriptions
- content consumption logs

### Required documents

- retention frameworks
- prior churn analyses
- engagement strategy docs

### Required dashboards

- cohort retention dashboard
- watch-time dashboard
- engagement health dashboard

### Expected Brain KOs

- retention metric definition KOs
- engagement claim KOs
- churn driver relationship KOs
- cohort glossary KOs

### Completion criteria

- the BI specialist can explain which engagement patterns most strongly predict
  retention at Filmnet and where uncertainty remains

---

## Domain 11 — Revenue and Finance

### Why it matters

Senior BI work must connect user behavior to commercial outcomes and explain
financial performance in business terms.

### Knowledge objectives

- understand bookings, billings, recognized revenue, net revenue, taxes,
  refunds, and discounts
- know gross margin drivers at a decision-useful level
- understand revenue bridges, variance analysis, and forecast interpretation
- distinguish finance truth from product or billing approximations

### Required artifacts

- finance metric glossary
- revenue bridge model
- variance analysis framework

### Required interviews

- CFO or finance lead
- FP&A owner
- revenue accounting owner
- BI lead

### Required databases

- finance warehouse
- billing and payments systems
- revenue recognition outputs if available

### Required documents

- finance definitions
- board pack definitions
- variance analysis templates

### Required dashboards

- revenue dashboard
- variance dashboard
- contribution or margin dashboard if available

### Expected Brain KOs

- finance metric definition KOs
- revenue-recognition claim KOs
- metric dependency relationship KOs
- variance explanation KOs

### Completion criteria

- the BI specialist can reconcile product-facing revenue language with
  finance-facing revenue language
- key finance metrics are consistently defined in Brain knowledge

---

## Domain 12 — Partner Contracts and Distribution

### Why it matters

Filmnet may distribute through partners, aggregators, app stores, telecoms, or
bundles. These materially affect revenue, attribution, churn, and reporting.

### Knowledge objectives

- understand distribution partners and contractual structures
- know revenue-sharing, acquisition ownership, data-sharing, and billing
  boundaries
- identify which metrics differ between direct and partner channels
- understand reporting lags and data limitations imposed by partners

### Required artifacts

- partner inventory
- distribution model map
- partner reporting limitation summary

### Required interviews

- partnerships lead
- finance lead
- BI lead
- legal or commercial operations

### Required databases

- partner reporting imports
- billing or settlement tables
- distribution channel attribution tables

### Required documents

- partner summaries
- contract abstracts
- reconciliation notes

### Required dashboards

- partner performance dashboard
- partner revenue dashboard
- partner churn dashboard

### Expected Brain KOs

- partner entity KOs
- contract-term claim KOs
- channel ownership relationship KOs
- partner reporting limitation claim KOs

### Completion criteria

- the BI specialist can explain which partner channels can and cannot be
  compared directly to direct channels

---

## Domain 13 — KPI System

### Why it matters

The BI specialist must know not just isolated metrics but the company KPI
system: which metrics matter, how they relate, who owns them, and which ones
drive decisions.

### Knowledge objectives

- identify all top-level business KPIs
- understand metric formulas, grain, ownership, refresh cadence, and intended
  audience
- understand leading and lagging indicators
- know where KPI definitions conflict or drift

### Required artifacts

- KPI catalog
- KPI ownership map
- metric lineage summaries

### Required interviews

- BI lead
- finance lead
- product analytics lead
- executive stakeholders

### Required databases

- metrics warehouse
- semantic layer or KPI tables

### Required documents

- KPI dictionaries
- board or exec reporting definitions
- historical KPI change logs

### Required dashboards

- executive KPI dashboard
- product KPI dashboard
- operational KPI dashboard

### Expected Brain KOs

- KPI entity KOs
- formula claim KOs
- ownership relationship KOs
- metric lineage relationship KOs

### Completion criteria

- the BI specialist can define and defend every top-tier KPI used at Filmnet
- ownership and lineage are documented for all critical KPIs

---

## Domain 14 — Product Analytics and Experimentation

### Why it matters

Senior BI work must distinguish causation from correlation and understand how
product decisions are tested.

### Knowledge objectives

- understand event taxonomy and analytics instrumentation quality
- know experimentation practices, rollout logic, and measurement pitfalls
- understand funnel design, conversion logic, and causal inference limitations
- identify the difference between metric movement and experiment impact

### Required artifacts

- event taxonomy map
- experimentation framework summary
- funnel catalog

### Required interviews

- product analytics lead
- experimentation owner
- engineering instrumentation lead
- PMs

### Required databases

- product analytics event warehouse
- experiment assignment tables
- feature flag or rollout logs

### Required documents

- event naming conventions
- A/B testing docs
- measurement guidelines

### Required dashboards

- experiment result dashboards
- funnel dashboards
- instrumentation quality dashboards

### Expected Brain KOs

- event entity KOs
- experiment entity KOs
- funnel definition KOs
- measurement caveat claim KOs

### Completion criteria

- the BI specialist can critique experiment results and identify invalid or weak
  conclusions

---

## Domain 15 — Data Warehouse and Source Landscape

### Why it matters

Even though the curriculum is not implementation-focused, a senior BI manager
must know where truth lives, which systems are authoritative, and where data is
weak or delayed.

### Knowledge objectives

- understand the warehouse topology and major source systems
- identify authoritative systems for core business entities and metrics
- understand freshness, latency, transformation layers, and key lineage breaks
- know where metric risk comes from in the data stack

### Required artifacts

- source-system inventory
- data lineage overview
- freshness and trust matrix

### Required interviews

- data engineering lead
- analytics engineering lead
- BI lead
- platform owner where needed

### Required databases

- warehouse
- critical OLTP read replicas
- analytics systems

### Required documents

- warehouse docs
- pipeline docs
- lineage notes
- data contracts

### Required dashboards

- warehouse health dashboard
- freshness dashboard
- pipeline quality dashboard

### Expected Brain KOs

- source system entity KOs
- lineage relationship KOs
- source-of-truth claim KOs
- freshness claim KOs

### Completion criteria

- the BI specialist can identify the authoritative source and known caveats for
  every critical metric family

---

## Domain 16 — Operational and Engineering Metrics

### Why it matters

Business outcomes are often shaped by operational quality, playback reliability,
app stability, support load, and delivery velocity.

### Knowledge objectives

- understand operational metrics relevant to business impact
- know how engineering quality affects retention, conversion, and satisfaction
- understand incidents, outages, crash spikes, and playback degradation in
  commercial terms

### Required artifacts

- operational metric map
- business-impact linkage summary
- quality-to-churn hypothesis map

### Required interviews

- engineering lead
- QA lead
- DevOps lead
- support lead

### Required databases

- observability data stores
- crash analytics
- playback telemetry
- incident systems

### Required documents

- SLO or reliability docs
- incident postmortems
- playback quality summaries

### Required dashboards

- playback success dashboard
- crash dashboard
- incident dashboard
- release quality dashboard

### Expected Brain KOs

- operational metric definition KOs
- incident relationship KOs
- quality-impact claim KOs

### Completion criteria

- the BI specialist can explain when a business change is likely driven by
  operational quality rather than market or content effects

---

## Domain 17 — Executive Reporting and Decision Making

### Why it matters

A senior BI manager must know what leadership needs to know, how they consume
information, and which forms of reporting actually drive decisions.

### Knowledge objectives

- understand executive reporting cadence and structure
- know the difference between board, executive, operational, and incident
  reporting
- understand which metrics are watched weekly, monthly, quarterly, and during
  crises
- know how executives interpret variance and uncertainty

### Required artifacts

- reporting calendar
- report-type catalog
- executive decision support map

### Required interviews

- CEO or founder
- CFO or finance lead
- BI lead
- executive assistant or strategy lead

### Required databases

- not primary; reporting may draw from curated metric layers already covered

### Required documents

- board packs
- weekly business reviews
- monthly business review templates
- incident update templates

### Required dashboards

- executive scorecard
- board reporting dashboard
- weekly business review dashboard

### Expected Brain KOs

- reporting artifact KOs
- cadence claim KOs
- executive audience relationship KOs
- decision-support claim KOs

### Completion criteria

- the BI specialist can produce the right level of explanation for the right
  audience and distinguish signal from noise in executive contexts

---

## Domain 18 — Forecasting and Decision Support

### Why it matters

Senior BI leaders are expected not only to explain what happened, but also what
is likely to happen and what levers matter most.

### Knowledge objectives

- understand Filmnet's forecast horizons and planning cadences
- know which inputs are controllable versus exogenous
- understand scenario planning, sensitivity analysis, and forecast failure modes
- connect forecasts to business decisions rather than abstract models

### Required artifacts

- forecast model inventory
- planning calendar
- driver tree for top metrics

### Required interviews

- FP&A owner
- BI lead
- product lead
- marketing lead

### Required databases

- historical KPI warehouse
- budget or plan inputs
- campaign and content schedule data where relevant

### Required documents

- forecast decks
- planning assumptions
- prior variance and forecast postmortems

### Required dashboards

- forecast versus actual dashboard
- driver sensitivity dashboard

### Expected Brain KOs

- forecast model claim KOs
- driver relationship KOs
- planning assumption claim KOs
- forecast variance lesson KOs

### Completion criteria

- the BI specialist can explain the major drivers behind Filmnet forecasts and
  articulate uncertainty credibly

---

## 5. Cross-Domain Brain Outcomes

By the end of the curriculum, the Brain should contain:

- a Filmnet business glossary
- a KPI catalog with ownership and lineage
- core customer, product, plan, partner, and content entity maps
- lifecycle models for customer, subscription, content, and payment flows
- contract and policy caveats that affect metric interpretation
- executive reporting definitions and cadence knowledge
- forecast-driver and decision-support knowledge

The specialist is not considered educated merely because it has read documents.
It is considered educated when these domains become durable organizational
knowledge with evidence and traceability.

---

## 6. Optimal Learning Order

The recommended sequence is:

1. Company
2. Business Model
3. Products
4. Subscription Model
5. Customer Lifecycle
6. Payments
7. CRM
8. Marketing and Acquisition
9. Retention and Engagement
10. Revenue and Finance
11. Content Licensing
12. Partner Contracts and Distribution
13. KPI System
14. Product Analytics and Experimentation
15. Data Warehouse and Source Landscape
16. Operational and Engineering Metrics
17. Executive Reporting and Decision Making
18. Forecasting and Decision Support

This order is deliberate:

- company and business model define the commercial frame
- products and subscriptions define the customer-facing engine
- lifecycle, payments, CRM, and marketing define movement through that engine
- retention, revenue, content, and partnerships define the business outcome
  layer
- KPI, analytics, and warehouse knowledge define the measurement system
- operational metrics explain business-impacting technical behavior
- executive reporting and forecasting transform understanding into leadership
  support

---

## 7. Dependency Graph

```text
Company
  -> Business Model
  -> Products

Business Model
  -> Subscription Model
  -> Revenue and Finance
  -> Partner Contracts and Distribution

Products
  -> Customer Lifecycle
  -> Product Analytics and Experimentation
  -> Operational and Engineering Metrics
  -> Content Licensing

Subscription Model
  -> Payments
  -> Customer Lifecycle
  -> Retention and Engagement

CRM
  -> Customer Lifecycle
  -> Marketing and Acquisition

Customer Lifecycle
  -> Marketing and Acquisition
  -> Retention and Engagement
  -> KPI System

Payments
  -> Revenue and Finance
  -> KPI System

Content Licensing
  -> Retention and Engagement
  -> Revenue and Finance

Partner Contracts and Distribution
  -> Revenue and Finance
  -> KPI System

Marketing and Acquisition
  -> KPI System
  -> Forecasting and Decision Support

Retention and Engagement
  -> KPI System
  -> Executive Reporting and Decision Making
  -> Forecasting and Decision Support

Revenue and Finance
  -> KPI System
  -> Executive Reporting and Decision Making
  -> Forecasting and Decision Support

Product Analytics and Experimentation
  -> KPI System
  -> Executive Reporting and Decision Making

Data Warehouse and Source Landscape
  -> KPI System
  -> Executive Reporting and Decision Making
  -> Forecasting and Decision Support

Operational and Engineering Metrics
  -> Executive Reporting and Decision Making

KPI System
  -> Executive Reporting and Decision Making
  -> Forecasting and Decision Support

Executive Reporting and Decision Making
  -> Forecasting and Decision Support
```

---

## 8. Graduation Standard

The BI specialist should be considered production-ready only when:

- all domains have been completed to the stated criteria
- business terms are consistent across the Brain
- critical KPI definitions are stable and evidenced
- the specialist can explain Filmnet coherently to an executive, a PM, a
  marketer, and a finance stakeholder without semantic contradictions
- the specialist can distinguish unknowns from knowns and identify where further
  stewardship is required

At that point, the profile has not merely learned data sources. It has learned
the business.
