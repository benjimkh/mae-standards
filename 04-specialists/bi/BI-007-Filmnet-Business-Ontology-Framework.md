# BI-007 — Filmnet Business Ontology Framework

**Document type:** Business Knowledge Framework  
**Status:** Draft  
**Version:** 1.0  
**Audience:** Executive stakeholders, BI leadership, Brain stewards, product leaders, analytics and data teams

---

## Abstract

This document defines the Filmnet Business Ontology Framework: the semantic
layer that connects executive language, business operations, product behavior,
financial interpretation, customer lifecycle logic, and technical systems into
one coherent business knowledge model.

The ontology exists because databases, schemas, tables, and events are not
enough. A senior BI specialist does not think in tables. It thinks in concepts
such as subscriber, churn, renewal, content availability, watch session,
campaign efficiency, partner revenue, and playback quality. The purpose of this
framework is to make those concepts explicit, governed, and reusable inside the
Filmnet Brain.

This ontology is intended to become a primary semantic source for BI reasoning,
reporting, forecasting, and executive decision support.

---

## 1. Purpose

The Filmnet Business Ontology exists to solve five recurring problems:

- executives use business terms that are not mapped cleanly to systems
- different teams use the same words differently
- technical systems encode business meaning implicitly rather than explicitly
- reports and dashboards drift because terminology is unstable
- analysts answer questions against tables instead of against concepts

The ontology provides the semantic bridge between:

- executive language
- operational language
- product language
- financial language
- analytical language
- system implementation language

---

## 2. Ontology Principles

The ontology follows these principles:

1. business concepts come before database objects
2. canonical definitions must be stable and governed
3. synonyms are allowed, ambiguity is not
4. every critical metric must attach to a defined concept
5. every major business concept must connect to systems, events, and ownership
6. deprecated terminology must remain traceable
7. ontology evolution must be explicit and versioned

---

## 3. Ontology Domain Structure

The ontology is organized into the following domains:

- Customer Identity Domain
- Subscription and Monetization Domain
- Revenue and Finance Domain
- Marketing and Acquisition Domain
- Content Domain
- Viewing and Playback Domain
- Discovery and Recommendation Domain
- Account and Access Domain
- CRM and Support Domain
- Product and Analytics Domain
- Engineering and Operations Domain
- Governance and Terminology Domain

Each concept below is described within one of these domains.

---

## 4. Customer Identity Domain

### Concept: Customer

- **Business definition:** A real-world person or household relationship that
  Filmnet attempts to acquire, serve, retain, and monetize.
- **Why it exists:** Filmnet exists to build long-term value through customer
  relationships, not merely transactions.
- **Business owner:** Growth, BI, CRM, executive leadership
- **Related concepts:** Account, Subscriber, Profile, Subscription, Campaign,
  Support Case
- **Lifecycle:** anonymous prospect -> identified user -> activated customer ->
  retained customer -> churned customer -> reactivated customer
- **State transitions:** acquisition, signup, first use, payment activation,
  inactivity, churn, winback
- **KPIs:** customer count, active customers, retained customers, churned
  customers, reactivated customers
- **Business rules:** one person may map to multiple technical identifiers; not
  every user is a paying customer; customer identity may be probabilistic across
  systems
- **Related database objects:** customer master records, CRM entities, identity
  linking tables, subscription ownership records
- **Related APIs:** customer profile APIs, CRM APIs, identity services
- **Related events:** signup, login, trial start, subscription purchase,
  cancellation, support contact
- **Required Knowledge Objects:** customer entity KO, lifecycle claim KOs,
  identity relationship KOs, ownership claim KOs
- **Common misunderstandings:** customer is often confused with account, user,
  subscriber, or profile
- **Executive questions:** How many customers do we truly have? Which customer
  segments matter most?
- **BI questions:** How is customer identity resolved across systems? What is a
  retained customer?
- **Operational questions:** Which system is authoritative for customer status?

### Concept: Subscriber

- **Business definition:** A customer with an active or recently active paid or
  entitled subscription relationship.
- **Why it exists:** Subscriber is the core commercial unit for subscription
  performance.
- **Business owner:** Subscription product, finance, BI
- **Related concepts:** Customer, Subscription, Plan, Renewal, Churn, Winback
- **Lifecycle:** new subscriber -> active subscriber -> grace subscriber ->
  at-risk subscriber -> churned subscriber -> reactivated subscriber
- **State transitions:** conversion, payment success, failed renewal,
  cancellation, lapse, reactivation
- **KPIs:** active subscribers, net adds, paid subscribers, churn rate,
  reactivation rate
- **Business rules:** a subscriber may not be the same as the account creator;
  partner-billed subscribers may have different visibility
- **Related database objects:** subscription records, entitlement tables,
  partner subscriber feeds
- **Related APIs:** subscription services, entitlement services
- **Related events:** subscription created, renewed, lapsed, cancelled,
  reactivated
- **Required Knowledge Objects:** subscriber entity KO, lifecycle claim KOs,
  churn definition KOs
- **Common misunderstandings:** subscriber is often confused with viewer or user
- **Executive questions:** Are subscribers growing? What drives subscriber loss?
- **BI questions:** Which subscriber states count as active?
- **Operational questions:** How are partner subscribers reconciled?

### Concept: Account

- **Business definition:** The technical and business container through which a
  customer accesses Filmnet services and billing relationships.
- **Why it exists:** Account unifies identity, billing, authentication, and
  service access.
- **Business owner:** Product, platform, support
- **Related concepts:** Customer, Profile, Authentication, Authorization,
  Subscription
- **Lifecycle:** created -> verified -> active -> suspended -> closed
- **State transitions:** signup, verification, lockout, suspension, closure
- **KPIs:** active accounts, verified accounts, multi-profile accounts, locked
  accounts
- **Business rules:** one account may support multiple profiles; account status
  may differ from subscription status
- **Related database objects:** accounts, auth tables, user credentials,
  profile linkage tables
- **Related APIs:** auth APIs, account settings APIs, identity APIs
- **Related events:** account creation, password reset, account suspension,
  profile creation
- **Required Knowledge Objects:** account entity KO, identity relationship KOs,
  status claim KOs
- **Common misunderstandings:** account is often treated as equivalent to
  customer
- **Executive questions:** How many real customers sit behind account counts?
- **BI questions:** Which counts should use account grain vs customer grain?
- **Operational questions:** What happens when account and subscription states
  disagree?

### Concept: Profile

- **Business definition:** A viewer-specific persona within an account used to
  personalize content, recommendations, viewing history, and household usage.
- **Why it exists:** Profiles separate household viewing behavior and preference
  patterns.
- **Business owner:** Product
- **Related concepts:** Account, Recommendation, Watch Session, Search
- **Lifecycle:** created -> active -> dormant -> deleted
- **State transitions:** create, edit, use, inactivity, delete
- **KPIs:** profiles per account, active profiles, profile engagement
- **Business rules:** profiles are not always unique people; child and shared
  profiles can distort personalization metrics
- **Related database objects:** profiles, viewing history, recommendation
  affinity tables
- **Related APIs:** profile APIs, personalization APIs
- **Related events:** profile created, selected, updated, deleted
- **Required Knowledge Objects:** profile entity KO, profile-to-account
  relationship KOs
- **Common misunderstandings:** profile is often mistaken for customer identity
- **Executive questions:** Are households deeply engaged or shallowly active?
- **BI questions:** Which engagement metrics use profile grain?
- **Operational questions:** How are deleted profiles handled historically?

---

## 5. Subscription and Monetization Domain

### Concept: Subscription

- **Business definition:** The contractual or entitlement relationship that
  grants a customer access to Filmnet under defined commercial terms.
- **Why it exists:** Subscription is the primary recurring commercial engine.
- **Business owner:** Subscription product, finance
- **Related concepts:** Subscriber, Plan, Trial, Renewal, Cancellation,
  Entitlement, Payment
- **Lifecycle:** created -> trialing or active -> renewing -> grace or paused ->
  cancelled or expired -> reactivated
- **State transitions:** purchase, activation, renewal, failed payment,
  cancellation, lapse, reactivation
- **KPIs:** active subscriptions, renewal rate, cancellation rate, churn rate,
  trial conversion rate
- **Business rules:** not all subscriptions are billed directly by Filmnet;
  entitlement may continue after billing failure under grace logic
- **Related database objects:** subscriptions, entitlements, billing schedules,
  partner subscription tables
- **Related APIs:** billing APIs, entitlement APIs, subscription management APIs
- **Related events:** subscription created, trial started, renewed, cancelled,
  expired
- **Required Knowledge Objects:** subscription entity KO, lifecycle claim KOs,
  entitlement relationship KOs
- **Common misunderstandings:** subscription is often confused with payment or
  plan
- **Executive questions:** Which subscription states drive real commercial
  exposure?
- **BI questions:** What counts as an active subscription?
- **Operational questions:** How are paused or grace subscriptions treated?

### Concept: Plan

- **Business definition:** The commercial package defining price, duration,
  entitlement scope, and billing rules for a subscription.
- **Why it exists:** Plans allow Filmnet to segment monetization and access.
- **Business owner:** Monetization product, finance
- **Related concepts:** Subscription, Package, Trial, Promotion, Renewal
- **Lifecycle:** proposed -> launched -> active -> revised -> deprecated
- **State transitions:** launch, price update, packaging change, retirement
- **KPIs:** plan mix, ARPU by plan, conversion by plan, churn by plan
- **Business rules:** plans may differ by geography, partner, promotion, or
  device ecosystem
- **Related database objects:** plan catalogs, pricing tables, entitlement maps
- **Related APIs:** pricing APIs, checkout APIs
- **Related events:** plan selected, plan upgraded, downgraded, retired
- **Required Knowledge Objects:** plan entity KO, pricing claim KOs, plan
  relationship KOs
- **Common misunderstandings:** plan is often confused with package or offer
- **Executive questions:** Which plans drive healthy revenue and retention?
- **BI questions:** How are plan changes normalized over time?
- **Operational questions:** Which systems own plan truth?

### Concept: Package

- **Business definition:** A bundled offering combining one or more commercial
  or access components presented as a customer-facing offer.
- **Why it exists:** Packaging supports merchandising, partner distribution, and
  differentiated value propositions.
- **Business owner:** Product, commercial partnerships
- **Related concepts:** Plan, Promotion, Partner, Subscription
- **Lifecycle:** designed -> launched -> active -> modified -> retired
- **State transitions:** launch, bundle change, partner rollout, retirement
- **KPIs:** package conversion, package retention, package margin
- **Business rules:** package structure may not map 1:1 to billing plans
- **Related database objects:** offer catalogs, package mapping tables
- **Related APIs:** commerce APIs, merchandising APIs
- **Related events:** package displayed, selected, purchased
- **Required Knowledge Objects:** package entity KO, package-plan relationship
  KOs
- **Common misunderstandings:** package is often conflated with plan
- **Executive questions:** Which bundles outperform standalone offers?
- **BI questions:** How do packages resolve to monetization logic?
- **Operational questions:** Which package logic is hardcoded vs configurable?

### Concept: Trial

- **Business definition:** A temporary access period intended to drive paid
  conversion.
- **Why it exists:** Trial reduces acquisition friction and supports growth.
- **Business owner:** Growth, monetization
- **Related concepts:** Subscription, Plan, Conversion, Churn
- **Lifecycle:** offered -> started -> active -> converted or expired
- **State transitions:** trial start, reminder, conversion, expiry
- **KPIs:** trial starts, trial conversion rate, post-trial retention
- **Business rules:** trials may be restricted by device, region, account
  history, or campaign source
- **Related database objects:** trial flags, subscription states, eligibility
  tables
- **Related APIs:** checkout, entitlement, promotion APIs
- **Related events:** trial started, trial reminder sent, converted, expired
- **Required Knowledge Objects:** trial definition KOs, eligibility claim KOs
- **Common misunderstandings:** trial start is often mistaken for paid
  subscriber acquisition
- **Executive questions:** Are trials creating real long-term value?
- **BI questions:** Which conversions count as successful trial outcomes?
- **Operational questions:** How is trial abuse prevented?

### Concept: Renewal

- **Business definition:** A successful continuation of a subscription into a
  new billing period.
- **Why it exists:** Renewal is the operational heartbeat of recurring revenue.
- **Business owner:** Subscription product, finance
- **Related concepts:** Subscription, Payment, Churn, Grace Period
- **Lifecycle:** upcoming -> attempted -> successful or failed -> recovered or
  lapsed
- **State transitions:** due, attempted, success, failure, retry, lapse
- **KPIs:** renewal rate, failed renewal rate, recovered renewal rate
- **Business rules:** auto-renew logic may differ by payment method or partner
- **Related database objects:** billing schedules, payment attempts, subscription
  status tables
- **Related APIs:** billing APIs, payment provider APIs
- **Related events:** renewal due, renewal success, renewal failure, retry
  success
- **Required Knowledge Objects:** renewal definition KOs, payment dependency
  KOs
- **Common misunderstandings:** cancellation intent and renewal failure are not
  the same
- **Executive questions:** What is hurting renewal performance?
- **BI questions:** How are retries and grace counted?
- **Operational questions:** Which failures are payment-driven vs policy-driven?

### Concept: Cancellation

- **Business definition:** The intentional or system-driven termination of
  future subscription continuation.
- **Why it exists:** Cancellation is a key lifecycle event and churn precursor.
- **Business owner:** Subscription product, support
- **Related concepts:** Churn, Winback, Renewal, Refund
- **Lifecycle:** active -> cancellation requested -> scheduled to end ->
  terminated
- **State transitions:** user cancel, support cancel, partner cancel, system
  cancel
- **KPIs:** cancellation rate, save rate, post-cancel reactivation
- **Business rules:** cancellation may not mean immediate access removal
- **Related database objects:** subscription status tables, support workflows,
  billing records
- **Related APIs:** self-service management, partner APIs
- **Related events:** cancel requested, cancel confirmed, access ended
- **Required Knowledge Objects:** cancellation definition KOs, lifecycle claim
  KOs
- **Common misunderstandings:** cancellation is often confused with churn
- **Executive questions:** Why are people deciding to leave?
- **BI questions:** When does a cancellation become churn?
- **Operational questions:** Which channels initiate cancellations?

### Concept: Churn

- **Business definition:** The loss of a previously retained subscriber or
  subscription relationship according to Filmnet's canonical definition.
- **Why it exists:** Churn is one of the most important health indicators in a
  subscription business.
- **Business owner:** Executive team, BI, growth, subscription product
- **Related concepts:** Cancellation, Retention, Winback, Renewal
- **Lifecycle:** active -> at risk -> churned -> reactivated or permanently lost
- **State transitions:** lapse, expiration, cancel completion, partner loss,
  reactivation
- **KPIs:** gross churn, net churn, voluntary churn, involuntary churn
- **Business rules:** churn must be defined precisely by business policy, not
  inferred loosely from inactivity
- **Related database objects:** subscription history, renewal failures, status
  transition logs
- **Related APIs:** subscription systems, partner feeds
- **Related events:** churn recognized, reactivation recognized
- **Required Knowledge Objects:** churn definition KOs, subtype claim KOs,
  lifecycle relationships
- **Common misunderstandings:** churn is often reported inconsistently across
  teams
- **Executive questions:** What are the true drivers of churn?
- **BI questions:** What is the canonical churn event?
- **Operational questions:** How quickly can churn be observed accurately?

### Concept: Retention

- **Business definition:** The sustained continuation of customer or subscriber
  value over time.
- **Why it exists:** Retention measures whether Filmnet is delivering lasting
  value.
- **Business owner:** Executive team, product, BI, growth
- **Related concepts:** Churn, Engagement, Cohort, Renewal
- **Lifecycle:** measured across cohorts and repeated periods
- **State transitions:** cohort entry, retained period, lapsed period,
  reactivated period
- **KPIs:** day/week/month retention, paid retention, cohort retention
- **Business rules:** retention depends on the grain used: user, profile,
  subscriber, or payer
- **Related database objects:** cohort tables, subscription history, engagement
  summaries
- **Related APIs:** analytics APIs
- **Related events:** return session, paid renewal, reactivation
- **Required Knowledge Objects:** retention definition KOs, cohort claim KOs
- **Common misunderstandings:** retention is often mixed with engagement
- **Executive questions:** Are we building habits or only short-term spikes?
- **BI questions:** Which retention grain is decision-correct?
- **Operational questions:** How do partner delays affect retention reporting?

### Concept: Winback

- **Business definition:** The successful reactivation of a churned or lapsed
  customer relationship.
- **Why it exists:** Winback measures the recoverability of lost demand.
- **Business owner:** Growth, lifecycle marketing
- **Related concepts:** Churn, Campaign, Promotion, Reactivation
- **Lifecycle:** churned -> targeted -> reactivated or lost
- **State transitions:** campaign sent, offer redeemed, subscription resumed
- **KPIs:** reactivation rate, winback ROI, time-to-reactivation
- **Business rules:** winback may be paid, promotional, or partner-driven
- **Related database objects:** lifecycle campaign tables, subscription history,
  promo redemption tables
- **Related APIs:** CRM and campaign APIs
- **Related events:** winback offer sent, offer redeemed, account reactivated
- **Required Knowledge Objects:** winback definition KOs, campaign relationships
- **Common misunderstandings:** winback is not the same as ordinary acquisition
- **Executive questions:** Can we cheaply recover lost subscribers?
- **BI questions:** Which reactivations count as winback?
- **Operational questions:** Which systems track winback origin?

---

## 6. Revenue and Finance Domain

### Concept: Revenue

- **Business definition:** The recognized commercial value generated by Filmnet
  under its defined accounting and business rules.
- **Why it exists:** Revenue is the top-level commercial output of Filmnet's
  operating model.
- **Business owner:** Finance, executive leadership
- **Related concepts:** Subscription, Payment, Invoice, Refund, Partner,
  Promotion
- **Lifecycle:** booked -> billed -> recognized -> adjusted where applicable
- **State transitions:** invoice creation, payment, recognition, refund,
  reversal
- **KPIs:** gross revenue, net revenue, recognized revenue, ARPU
- **Business rules:** revenue reporting must distinguish commercial logic from
  accounting timing
- **Related database objects:** finance ledgers, invoice tables, billing data,
  settlement feeds
- **Related APIs:** finance systems, billing systems
- **Related events:** invoice issued, payment captured, refund processed, revenue
  recognized
- **Required Knowledge Objects:** revenue definition KOs, finance claim KOs,
  dependency relationships
- **Common misunderstandings:** revenue is often confused with cash or billed
  amount
- **Executive questions:** What is growing and what is deteriorating?
- **BI questions:** Which revenue definition is the official one for each
  audience?
- **Operational questions:** Where do timing differences originate?

### Concept: Payment

- **Business definition:** A monetary transaction attempt or completion used to
  satisfy a subscription or commercial obligation.
- **Why it exists:** Payment enables monetization and renewal continuity.
- **Business owner:** Finance operations, monetization
- **Related concepts:** Subscription, Invoice, Refund, Chargeback
- **Lifecycle:** initiated -> authorized -> captured or failed -> settled ->
  refunded or disputed
- **State transitions:** auth, capture, decline, retry, settlement, refund
- **KPIs:** payment success rate, decline rate, recovery rate
- **Business rules:** payment state does not always equal subscription state
- **Related database objects:** payment transactions, provider responses,
  settlement tables
- **Related APIs:** payment provider APIs, billing APIs
- **Related events:** payment initiated, succeeded, failed, retried
- **Required Knowledge Objects:** payment entity KOs, state claim KOs
- **Common misunderstandings:** payment success is not identical to revenue
  recognition
- **Executive questions:** Are payment failures becoming a growth problem?
- **BI questions:** Which payment outcomes create churn?
- **Operational questions:** Which providers or methods underperform?

### Concept: Invoice

- **Business definition:** The formal billing record representing a commercial
  charge to a customer or partner.
- **Why it exists:** Invoices are required for billing traceability and
  financial accountability.
- **Business owner:** Finance
- **Related concepts:** Revenue, Payment, Refund, Subscription
- **Lifecycle:** issued -> outstanding -> paid or voided -> adjusted
- **State transitions:** creation, payment, cancellation, adjustment
- **KPIs:** invoice count, paid rate, overdue rate, average invoice value
- **Business rules:** invoices may not exist in all partner-billed scenarios
- **Related database objects:** invoice headers, invoice lines, reconciliation
  tables
- **Related APIs:** billing APIs, finance APIs
- **Related events:** invoice issued, paid, adjusted, voided
- **Required Knowledge Objects:** invoice entity KOs, finance relationship KOs
- **Common misunderstandings:** invoice issuance is not always equal to earned
  revenue
- **Executive questions:** Where do invoice leaks or delays exist?
- **BI questions:** Which channels invoice directly vs indirectly?
- **Operational questions:** How are partial adjustments handled?

### Concept: Refund

- **Business definition:** A reversal of previously collected customer funds
  according to policy or operational necessity.
- **Why it exists:** Refunds affect revenue, customer satisfaction, and risk.
- **Business owner:** Finance operations, support
- **Related concepts:** Payment, Revenue, Cancellation, Chargeback
- **Lifecycle:** requested -> approved or denied -> processed -> settled
- **State transitions:** refund initiated, approved, processed, completed
- **KPIs:** refund rate, refund amount, refund reasons
- **Business rules:** refund policy may vary by source channel or partner
- **Related database objects:** refunds tables, payment reversals, support case
  links
- **Related APIs:** billing, support, finance APIs
- **Related events:** refund requested, approved, completed
- **Required Knowledge Objects:** refund definition KOs, policy claim KOs
- **Common misunderstandings:** refunds are often mixed with chargebacks
- **Executive questions:** Are refunds signaling product or support failure?
- **BI questions:** Which refunds should reduce net revenue?
- **Operational questions:** Who has authority to issue refunds?

### Concept: Promotion

- **Business definition:** A commercial incentive used to influence acquisition,
  conversion, winback, upsell, or retention behavior.
- **Why it exists:** Promotions shape demand and pricing realization.
- **Business owner:** Growth, monetization
- **Related concepts:** Plan, Campaign, Trial, Revenue, Winback
- **Lifecycle:** designed -> launched -> redeemed or expired -> analyzed
- **State transitions:** publish, redemption, expiry, suspension
- **KPIs:** redemption rate, conversion uplift, promo-driven ARPU, promo churn
- **Business rules:** promotions may alter plan economics without changing core
  plan structure
- **Related database objects:** promo catalogs, redemption tables, pricing
  adjustments
- **Related APIs:** offer APIs, checkout APIs, campaign systems
- **Related events:** promo viewed, applied, redeemed, expired
- **Required Knowledge Objects:** promotion entity KOs, campaign relationships,
  pricing claim KOs
- **Common misunderstandings:** promotions can distort reported subscriber and
  revenue quality
- **Executive questions:** Are promotions creating value or masking weakness?
- **BI questions:** Which cohorts should be isolated by promotion exposure?
- **Operational questions:** How are promo rules enforced technically?

---

## 7. Marketing and Acquisition Domain

### Concept: Campaign

- **Business definition:** A coordinated marketing effort aimed at influencing a
  target audience toward a measurable action.
- **Why it exists:** Campaigns operationalize acquisition, winback, and
  engagement strategy.
- **Business owner:** Marketing, growth
- **Related concepts:** Promotion, Channel, Customer, Winback
- **Lifecycle:** planned -> launched -> active -> completed -> evaluated
- **State transitions:** launch, optimization, pause, completion
- **KPIs:** impressions, CTR, CAC, conversion, retained cohort value
- **Business rules:** attribution may be incomplete or delayed; not every
  campaign owns final conversion
- **Related database objects:** campaign tables, attribution tables, CRM
  engagement logs
- **Related APIs:** ad platforms, CRM systems, analytics APIs
- **Related events:** impression, click, install, signup, conversion
- **Required Knowledge Objects:** campaign entity KOs, attribution claim KOs
- **Common misunderstandings:** campaign success is often over-attributed to
  last touch
- **Executive questions:** Which campaigns create durable subscribers?
- **BI questions:** What attribution model is being used?
- **Operational questions:** How quickly are campaign outcomes visible?

### Concept: Partner

- **Business definition:** An external organization that distributes, bills,
  bundles, licenses, promotes, or otherwise participates in Filmnet's value
  chain.
- **Why it exists:** Partners expand reach, revenue, and distribution paths.
- **Business owner:** Partnerships, finance, legal
- **Related concepts:** Subscription, Revenue, Package, Content Licensing
- **Lifecycle:** identified -> negotiated -> active -> renewed or terminated
- **State transitions:** onboarding, launch, contract change, offboarding
- **KPIs:** partner subscriber base, partner revenue, partner churn, partner
  margin
- **Business rules:** partner data may be incomplete, delayed, or differently
  defined from direct channels
- **Related database objects:** partner settlements, partner subscriber feeds,
  partner contract registries
- **Related APIs:** partner reporting APIs
- **Related events:** partner import, partner activation, contract renewal
- **Required Knowledge Objects:** partner entity KOs, contract claim KOs,
  reporting caveat KOs
- **Common misunderstandings:** partner performance is often compared unfairly
  to direct channels
- **Executive questions:** Which partners are strategic vs dilutive?
- **BI questions:** Which partner metrics are directly comparable?
- **Operational questions:** What is the reporting lag by partner?

---

## 8. Content Domain

### Concept: Content

- **Business definition:** A licensable or ownable media asset offered to
  audiences through Filmnet.
- **Why it exists:** Content is the primary demand driver in a streaming
  business.
- **Business owner:** Content operations, content strategy
- **Related concepts:** Movie, Series, Episode, Season, Playback, Recommendation
- **Lifecycle:** acquired -> onboarded -> available -> promoted -> expired or
  removed
- **State transitions:** rights acquired, published, window changed, removed
- **KPIs:** active catalog size, watch share, content-driven acquisition,
  completion
- **Business rules:** content availability depends on rights, geography, and
  device restrictions
- **Related database objects:** content catalog tables, metadata tables, rights
  tables
- **Related APIs:** catalog APIs, metadata APIs
- **Related events:** content published, viewed, expired
- **Required Knowledge Objects:** content entity KOs, rights relationship KOs,
  lifecycle claim KOs
- **Common misunderstandings:** content popularity is often analyzed without
  availability context
- **Executive questions:** Which content truly drives value?
- **BI questions:** Which content metrics are normalized for availability?
- **Operational questions:** Who owns content metadata correctness?

### Concept: Movie

- **Business definition:** A standalone film item in the Filmnet catalog.
- **Why it exists:** Movies are a primary content class with distinct viewing
  and licensing patterns.
- **Business owner:** Content operations
- **Related concepts:** Content, Playback, Completion, Recommendation
- **Lifecycle:** ingested -> available -> promoted -> expired
- **State transitions:** publish, metadata update, rights expiry
- **KPIs:** movie starts, completion rate, watch time, acquisition impact
- **Business rules:** some movie records may have multiple versions or regional
  variants
- **Related database objects:** content type tables, metadata variants
- **Related APIs:** catalog and metadata APIs
- **Related events:** title impression, play start, completion
- **Required Knowledge Objects:** movie entity KOs, content taxonomy KOs
- **Common misunderstandings:** movie title counts may be inflated by variants
- **Executive questions:** Which films create outsized engagement?
- **BI questions:** How are alternate cuts or versions handled?
- **Operational questions:** How are rights windows mapped to variants?

### Concept: Series

- **Business definition:** A multi-episode content franchise organized across
  seasons and episodes.
- **Why it exists:** Series often drive repeat engagement and retention.
- **Business owner:** Content operations
- **Related concepts:** Season, Episode, Completion, Retention
- **Lifecycle:** licensed or produced -> published -> expanded -> completed or
  retired
- **State transitions:** series launch, season addition, rights expiry
- **KPIs:** series starts, series completion, episode progression, retention
  lift
- **Business rules:** series engagement depends on sequencing and season
  availability
- **Related database objects:** series metadata, season tables, episode tables
- **Related APIs:** catalog APIs, progression APIs
- **Related events:** series impression, episode play, season completion
- **Required Knowledge Objects:** series entity KOs, hierarchy relationships
- **Common misunderstandings:** title-level reporting often ignores hierarchy
- **Executive questions:** Which series sustain long-term subscriber value?
- **BI questions:** How is series completion defined?
- **Operational questions:** What happens when seasons expire unevenly?

### Concept: Season

- **Business definition:** A grouped subdivision of a series containing related
  episodes.
- **Why it exists:** Seasons structure release strategy, binge behavior, and
  progression analysis.
- **Business owner:** Content operations
- **Related concepts:** Series, Episode, Completion
- **Lifecycle:** planned or licensed -> published -> active -> expired
- **State transitions:** launch, partial availability, expiry
- **KPIs:** season starts, season completion, episode drop-off
- **Business rules:** season availability may differ across territories
- **Related database objects:** season metadata, rights tables
- **Related APIs:** catalog APIs
- **Related events:** season viewed, season completed
- **Required Knowledge Objects:** season entity KOs, hierarchy claim KOs
- **Common misunderstandings:** season behavior is often collapsed into series
  behavior
- **Executive questions:** Are viewers dropping between seasons?
- **BI questions:** What constitutes a season completion?
- **Operational questions:** How are split-season releases represented?

### Concept: Episode

- **Business definition:** A single installment within a season of a series.
- **Why it exists:** Episode-level progression is central to engagement and
  drop-off analysis.
- **Business owner:** Content operations
- **Related concepts:** Series, Season, Playback, Completion
- **Lifecycle:** ingested -> available -> viewed -> expired
- **State transitions:** publish, metadata correction, expiry
- **KPIs:** starts, completion, next-episode conversion, abandonment
- **Business rules:** short episodes and trailers may distort completion logic
- **Related database objects:** episode tables, playback logs
- **Related APIs:** playback and catalog APIs
- **Related events:** episode play, pause, complete
- **Required Knowledge Objects:** episode entity KOs, progression relationships
- **Common misunderstandings:** episode completion is often compared across
  incomparable formats
- **Executive questions:** Where are viewers dropping in key series?
- **BI questions:** How should incomplete short-form content be treated?
- **Operational questions:** Which metadata errors break episode sequencing?

---

## 9. Viewing and Playback Domain

### Concept: Watch Session

- **Business definition:** A bounded viewing interaction in which a user or
  profile consumes one or more content assets.
- **Why it exists:** Watch sessions are the core behavioral unit for engagement
  analysis.
- **Business owner:** Product analytics, BI
- **Related concepts:** Playback, Completion, Recommendation, Search, Profile
- **Lifecycle:** started -> active -> paused or interrupted -> ended
- **State transitions:** play, pause, resume, stop, session timeout
- **KPIs:** sessions per user, average session duration, sessions per subscriber
- **Business rules:** session stitching may vary across devices and telemetry
  systems
- **Related database objects:** playback sessions, event logs, heartbeats
- **Related APIs:** playback telemetry APIs
- **Related events:** session started, heartbeat, stop, error
- **Required Knowledge Objects:** watch-session entity KOs, telemetry claim KOs
- **Common misunderstandings:** session counts can vary by stitching rules
- **Executive questions:** Are people actually watching more?
- **BI questions:** What starts and ends a session canonically?
- **Operational questions:** Which platforms under-report sessions?

### Concept: Playback

- **Business definition:** The technical and behavioral process of streaming
  content to a user device.
- **Why it exists:** Playback quality determines experience quality and strongly
  influences retention.
- **Business owner:** Engineering, product, BI for interpretation
- **Related concepts:** Watch Session, Completion, Device, Playback Failure
- **Lifecycle:** request -> start -> stream -> complete or fail
- **State transitions:** start requested, playback started, buffering, error,
  complete
- **KPIs:** playback success rate, startup time, buffering rate, error rate
- **Business rules:** success definitions may differ by platform or session
  duration threshold
- **Related database objects:** playback telemetry, device logs, CDN analytics
- **Related APIs:** playback services, telemetry collectors
- **Related events:** playback request, success, rebuffer, fail, end
- **Required Knowledge Objects:** playback definition KOs, quality claim KOs
- **Common misunderstandings:** content start and playback success are not always
  equivalent
- **Executive questions:** Is quality hurting customer value?
- **BI questions:** What definition of playback success is used?
- **Operational questions:** Which failure modes dominate by platform?

### Concept: Completion

- **Business definition:** The extent to which a user meaningfully consumes a
  piece of content or a sequence of content.
- **Why it exists:** Completion indicates content fit, engagement quality, and
  recommendation relevance.
- **Business owner:** Product analytics, content strategy
- **Related concepts:** Playback, Watch Session, Episode, Movie, Retention
- **Lifecycle:** content started -> partial consumption -> completed or
  abandoned
- **State transitions:** threshold passed, content finished, series completed
- **KPIs:** completion rate, abandonment rate, progression rate
- **Business rules:** completion thresholds may vary by content type
- **Related database objects:** playback progress tables, event logs
- **Related APIs:** telemetry and progress APIs
- **Related events:** progress update, completion reached
- **Required Knowledge Objects:** completion definition KOs, threshold claim KOs
- **Common misunderstandings:** completion is often defined inconsistently across
  teams
- **Executive questions:** Are viewers finding content worth finishing?
- **BI questions:** Which threshold constitutes a completion?
- **Operational questions:** How is scrubbing or replay treated?

---

## 10. Discovery and Recommendation Domain

### Concept: Recommendation

- **Business definition:** A ranked content suggestion presented to increase
  discovery, engagement, and retention.
- **Why it exists:** Recommendation systems help convert large catalogs into
  relevant user experiences.
- **Business owner:** Product, personalization teams
- **Related concepts:** Profile, Watch Session, Content, Search, Completion
- **Lifecycle:** candidate generation -> ranking -> impression -> click or
  ignore -> downstream watch outcome
- **State transitions:** recommendation served, clicked, watched, ignored
- **KPIs:** CTR, watch conversion, downstream completion, retention impact
- **Business rules:** recommendation quality must be evaluated beyond click rate
- **Related database objects:** ranking logs, recommendation impression tables,
  watch follow-through tables
- **Related APIs:** personalization APIs
- **Related events:** recommendation served, clicked, watched
- **Required Knowledge Objects:** recommendation entity KOs, ranking claim KOs
- **Common misunderstandings:** high CTR does not guarantee long-term value
- **Executive questions:** Are recommendations driving better viewing outcomes?
- **BI questions:** What downstream metric is the correct success measure?
- **Operational questions:** Which contexts show recommendation quality decay?

### Concept: Search

- **Business definition:** The user intent expression process through which a
  viewer actively seeks content or information in Filmnet.
- **Why it exists:** Search captures explicit demand and reveals catalog gaps,
  metadata quality issues, and discovery friction.
- **Business owner:** Product
- **Related concepts:** Recommendation, Content, Watch Session
- **Lifecycle:** query entered -> results returned -> content selected or no
  result -> playback or abandonment
- **State transitions:** query, result impression, click, reformulation,
  abandonment
- **KPIs:** search success rate, zero-result rate, search-to-play conversion
- **Business rules:** search quality is shaped by metadata completeness and
  ranking policy
- **Related database objects:** search logs, query analytics tables
- **Related APIs:** search APIs
- **Related events:** query submitted, result clicked, search abandoned
- **Required Knowledge Objects:** search definition KOs, quality claim KOs
- **Common misunderstandings:** low search volume does not imply low demand
- **Executive questions:** Are we helping users find what they want?
- **BI questions:** How is search success defined?
- **Operational questions:** Which queries expose metadata failures?

---

## 11. Account and Access Domain

### Concept: Device

- **Business definition:** A hardware and software endpoint through which a user
  accesses Filmnet.
- **Why it exists:** Device context shapes acquisition, playback quality,
  engagement, and entitlement behavior.
- **Business owner:** Product, engineering
- **Related concepts:** Playback, Authentication, Account
- **Lifecycle:** first seen -> active -> dormant -> obsolete
- **State transitions:** registration, app install, version upgrade, inactivity
- **KPIs:** active devices, device mix, playback quality by device
- **Business rules:** device identifiers may be unstable or privacy-limited
- **Related database objects:** device dimension tables, telemetry tables
- **Related APIs:** device registration and telemetry APIs
- **Related events:** app launch, device registration, playback event
- **Required Knowledge Objects:** device entity KOs, device quality claim KOs
- **Common misunderstandings:** device counts do not equal customer counts
- **Executive questions:** Which devices create the best and worst experiences?
- **BI questions:** How is device identity deduplicated?
- **Operational questions:** Which app versions are degrading quality?

### Concept: Authentication

- **Business definition:** The process by which Filmnet verifies user identity.
- **Why it exists:** Authentication secures access and enables account-bound
  experiences.
- **Business owner:** Platform, security
- **Related concepts:** Authorization, Account, Device
- **Lifecycle:** credential issued -> authentication attempt -> success or
  failure -> session continuation
- **State transitions:** login, refresh, failure, reset
- **KPIs:** login success rate, auth failure rate, reset rate
- **Business rules:** authentication state does not imply entitlement state
- **Related database objects:** auth tables, session stores, identity logs
- **Related APIs:** auth APIs
- **Related events:** login success, login failure, password reset
- **Required Knowledge Objects:** authentication definition KOs, access claim
  KOs
- **Common misunderstandings:** login issues can be mistaken for churn signals
- **Executive questions:** Is access friction hurting conversion or retention?
- **BI questions:** What is the business impact of auth failure by platform?
- **Operational questions:** Which auth paths fail most often?

### Concept: Authorization

- **Business definition:** The process by which Filmnet determines what an
  authenticated account or profile is permitted to access.
- **Why it exists:** Authorization enforces entitlement, profile policy, and
  content restrictions.
- **Business owner:** Platform, product
- **Related concepts:** Authentication, Subscription, Entitlement, Content
- **Lifecycle:** request evaluated -> allowed or denied -> access logged
- **State transitions:** permission check, entitlement resolution, denial
- **KPIs:** authorization success rate, entitlement denial rate
- **Business rules:** authorization depends on plan, geography, device, profile,
  and rights constraints
- **Related database objects:** entitlement tables, policy tables, access logs
- **Related APIs:** entitlement APIs, policy engines
- **Related events:** access granted, access denied, entitlement refreshed
- **Required Knowledge Objects:** authorization definition KOs, entitlement rule
  KOs
- **Common misunderstandings:** authorization failures are often mislabeled as
  playback failures
- **Executive questions:** Are customers being blocked incorrectly?
- **BI questions:** Which denials are expected versus harmful?
- **Operational questions:** Which policy checks cause false negatives?

---

## 12. CRM and Support Domain

### Concept: CRM

- **Business definition:** The managed record of customer identity, contact,
  lifecycle, campaign, and service interactions used for relationship
  management.
- **Why it exists:** CRM supports growth, support, retention, and customer
  understanding.
- **Business owner:** Marketing operations, customer operations
- **Related concepts:** Customer, Campaign, Support Case, Winback
- **Lifecycle:** record created -> enriched -> updated -> segmented -> archived
- **State transitions:** sync, enrichment, suppression, archival
- **KPIs:** CRM completeness, reachable audience size, CRM-linked conversion
- **Business rules:** CRM often contains derived and stale fields that are not
  primary truth
- **Related database objects:** CRM entities, segment tables, contact logs
- **Related APIs:** CRM APIs, marketing automation APIs
- **Related events:** contact updated, segment entered, campaign sent
- **Required Knowledge Objects:** CRM entity KOs, source-of-truth caveat KOs
- **Common misunderstandings:** CRM is often treated as universal customer truth
- **Executive questions:** Can we trust the customer lens we market through?
- **BI questions:** Which CRM fields are authoritative?
- **Operational questions:** How quickly do CRM updates propagate?

### Concept: Support Case

- **Business definition:** A discrete customer issue, request, or problem record
  managed by support operations.
- **Why it exists:** Support cases reveal friction, quality issues, and customer
  pain.
- **Business owner:** Support operations
- **Related concepts:** Customer, Refund, Cancellation, Playback, Account
- **Lifecycle:** opened -> triaged -> in progress -> resolved or escalated ->
  closed
- **State transitions:** ticket created, assigned, responded, resolved
- **KPIs:** ticket volume, resolution time, reopen rate, refund-linked cases
- **Business rules:** support cases may map to product, billing, or operational
  root causes
- **Related database objects:** support tickets, contact reasons, resolution
  codes
- **Related APIs:** support platforms, CRM integrations
- **Related events:** case opened, updated, resolved, escalated
- **Required Knowledge Objects:** support-case entity KOs, resolution code claim
  KOs
- **Common misunderstandings:** ticket volume alone is a poor quality proxy
- **Executive questions:** What pain points are customers telling us about?
- **BI questions:** Which support reasons predict churn?
- **Operational questions:** Which workflows create avoidable case volume?

---

## 13. Product and Analytics Domain

### Concept: Analytics

- **Business definition:** The structured measurement and interpretation layer
  used to understand Filmnet performance and behavior.
- **Why it exists:** Analytics turns raw operational events into decision-grade
  knowledge.
- **Business owner:** BI, product analytics, data teams
- **Related concepts:** KPI, Event, Experiment, Recommendation, Watch Session
- **Lifecycle:** event captured -> processed -> modeled -> reported -> reviewed
- **State transitions:** instrumentation, ingestion, transformation, metric
  publication
- **KPIs:** data freshness, metric adoption, dashboard usage, metric trust
- **Business rules:** analytics outputs are only valid if ontology and metric
  definitions remain stable
- **Related database objects:** event stores, semantic layers, KPI tables
- **Related APIs:** analytics collection and reporting APIs
- **Related events:** event emitted, metric refreshed, dashboard viewed
- **Required Knowledge Objects:** analytics entity KOs, metric lineage KOs
- **Common misunderstandings:** analytics is often treated as neutral despite
  definition choices
- **Executive questions:** Which numbers should we trust?
- **BI questions:** What semantic layer defines each KPI?
- **Operational questions:** Where does instrumentation fail?

---

## 14. Engineering and Operations Domain

### Concept: Engineering

- **Business definition:** The function responsible for building and maintaining
  the technical systems that deliver Filmnet's product.
- **Why it exists:** Engineering determines product capability, speed, and
  quality.
- **Business owner:** CTO and engineering leadership
- **Related concepts:** Playback, Operations, Analytics, QA
- **Lifecycle:** plan -> build -> deploy -> monitor -> improve
- **State transitions:** release, rollback, incident, fix
- **KPIs:** deployment frequency, defect rate, crash rate, playback success
- **Business rules:** engineering metrics matter insofar as they affect customer
  and business outcomes
- **Related database objects:** deployment logs, telemetry tables, incident logs
- **Related APIs:** observability and CI/CD APIs
- **Related events:** deploy, rollback, incident, error spike
- **Required Knowledge Objects:** engineering-impact claim KOs, ownership KOs
- **Common misunderstandings:** engineering health is often separated from
  business health
- **Executive questions:** Which technical issues threaten business outcomes?
- **BI questions:** How do reliability changes affect retention?
- **Operational questions:** Which services drive incidents?

### Concept: Operations

- **Business definition:** The organizational processes and systems that keep
  Filmnet functioning day to day across content, support, finance, and platform
  execution.
- **Why it exists:** Operations translate strategy and systems into reliable
  execution.
- **Business owner:** Operations leadership, domain-specific owners
- **Related concepts:** Support, Finance, Content, Engineering, CRM
- **Lifecycle:** process designed -> executed -> monitored -> improved
- **State transitions:** intake, execution, escalation, closure
- **KPIs:** SLA attainment, operational backlog, process defect rate
- **Business rules:** operational delays often explain reporting lag and customer
  friction
- **Related database objects:** workflow tables, operational queues, incident
  registries
- **Related APIs:** workflow systems, ticketing systems
- **Related events:** task created, escalated, resolved
- **Required Knowledge Objects:** operational process KOs, ownership KOs
- **Common misunderstandings:** operations issues are often invisible in topline
  metrics until too late
- **Executive questions:** Which operational bottlenecks are hurting outcomes?
- **BI questions:** Which metrics require operational context to interpret?
- **Operational questions:** Where are handoff failures occurring?

---

## 15. Business Glossary

The ontology must produce a governed glossary containing:

- canonical term
- approved definition
- synonyms
- deprecated synonyms
- scope notes
- term owner
- related concepts

### Canonical definition examples

- **Customer:** the real-world commercial relationship Filmnet seeks to acquire
  and retain
- **Subscriber:** a customer with an active or recently active entitlement-based
  subscription relationship according to policy
- **Subscription:** the commercial or entitlement agreement governing access
- **Churn:** the formal loss of a subscriber relationship according to canonical
  BI definition
- **Retention:** the sustained continuation of customer or subscriber value over
  time, measured at a declared grain
- **Revenue:** recognized commercial value according to finance and BI policy

### Example synonyms

- customer: user, member, household account holder
- subscriber: paying user, active payer, entitled member
- cancellation: cancel request, stop renewal
- churn: lost subscriber, lapsed payer
- recommendation: suggested content, personalized suggestion

### Deprecated terms

The glossary must explicitly flag ambiguous or harmful terms such as:

- “user” when customer, profile, or account is intended
- “active” when no grain or timeframe is declared
- “revenue” when billing, cash, or recognized revenue are mixed
- “churned user” when canonical churn applies only to subscriber definitions

---

## 16. Concept Relationship Graph

The ontology should maintain a concept relationship graph connecting major
concepts.

Illustrative structure:

```text
Customer
  -> owns Account
  -> may become Subscriber
  -> receives Campaign
  -> may open Support Case

Account
  -> contains Profile
  -> authenticates through Authentication
  -> receives Authorization decisions
  -> may hold Subscription

Subscription
  -> linked to Plan
  -> may begin with Trial
  -> renews through Payment
  -> may end in Cancellation
  -> may become Churn
  -> may be recovered through Winback

Plan
  -> may be sold inside Package
  -> may be modified by Promotion

Partner
  -> may distribute Subscription
  -> may influence Revenue reporting

Content
  -> specialized as Movie or Series
Series
  -> contains Season
Season
  -> contains Episode

Profile
  -> generates Watch Session
Watch Session
  -> contains Playback events
Playback
  -> may lead to Completion

Recommendation
  -> influences Watch Session
Search
  -> influences Watch Session

Campaign
  -> may drive Customer acquisition
  -> may support Winback

CRM
  -> stores Customer relationship context
Support Case
  -> may relate to Cancellation, Refund, Playback, or Account issues

Revenue
  -> depends on Subscription, Payment, Refund, Partner terms, Promotion effects
```

---

## 17. Required Knowledge Object Model

For ontology concepts to become usable Brain knowledge, the ontology should
yield:

- concept entity KOs
- canonical definition claim KOs
- ownership relationship KOs
- lifecycle claim KOs
- state transition relationship KOs
- business rule claim KOs
- KPI definition relationship KOs
- system mapping relationship KOs
- deprecated-term claim KOs
- synonym relationship KOs

---

## 18. Terminology Governance

### Ownership

Each major ontology domain should have:

- a business owner
- a BI owner
- a steward responsible for definition integrity

### Governance responsibilities

Governance must ensure:

- canonical definitions remain stable
- synonyms are documented
- deprecated terms are not silently reused
- executive reporting aligns with ontology language
- metric definitions reference ontology concepts explicitly

### Governance triggers

Terminology review should occur when:

- a new product or plan launches
- a KPI is introduced or revised
- finance changes a core definition
- support or operations introduce a new major workflow
- teams use conflicting language for the same concept

---

## 19. Ontology Evolution Process

The ontology must evolve deliberately.

### Change types

- new concept introduced
- canonical definition revised
- relationship added or reclassified
- synonym approved
- term deprecated
- domain split or merged

### Evolution rules

- no critical concept may change silently
- breaking definition changes require versioning and stewardship review
- deprecated terms must retain historical traceability
- KPI and report owners must be notified when core business language changes

### Review inputs

Ontology change review should consider:

- executive language
- finance language
- product usage
- support usage
- technical system constraints
- BI reporting impact

---

## 20. Ontology Versioning

The ontology should use explicit versioning with:

- current version
- effective date
- superseded definitions
- migration notes for terminology changes
- impacted KPI or report areas

Versioning must allow Filmnet to answer:

- what did this term mean at the time of a historical report
- when did the official definition change
- which dashboards or analyses were affected

---

## 21. Common Semantic Failure Modes

The ontology is specifically intended to prevent:

- counting profiles as customers
- counting trial users as paid subscribers
- mixing billing with recognized revenue
- equating cancellation requests with realized churn
- evaluating content performance without rights-window context
- treating recommendation clicks as proof of recommendation value
- using “active” without specifying grain and period
- comparing partner channels to direct channels without semantic normalization

---

## 22. Executive, BI, and Operational Usage

### Executive usage

Executives should use the ontology to:

- ask questions consistently
- interpret reports using stable language
- reduce semantic debate in meetings

### BI usage

BI should use the ontology to:

- define metrics against business concepts
- design dashboards grounded in canonical meaning
- detect terminology drift early

### Operational usage

Operations, support, product, and finance should use the ontology to:

- align workflows with shared language
- reduce reporting mismatches
- make handoffs less ambiguous

---

## 23. Summary

BI-007 defines the Filmnet Business Ontology Framework: the semantic layer that
connects executive language, business concepts, metrics, systems, and Brain
knowledge into one coherent model.

Its purpose is to ensure that Filmnet's BI specialist reasons from concepts such
as customer, subscriber, churn, recommendation, playback, revenue, partner, and
support case rather than reasoning directly from raw tables. Once established,
the ontology becomes the foundation for every serious BI output: reports,
dashboards, insights, forecasts, and recommendations.
