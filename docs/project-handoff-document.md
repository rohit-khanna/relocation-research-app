# Project handoff: relocation research app

## Idea
Web app to help families relocating for work research neighborhoods (schools, crime,
transit, rent, amenities, flood/air quality, etc.) with source + date on every data
point, no login required for reports.

## Decisions (settled - don't reopen)
- Keeping this idea: I like the domain and the messy-data problem. Not switching.
- Target user: H-1B families leaving the US. Long-term destinations: UK, Canada,
  India-return (same persona, three destinations).
- SCOPE FREEZE until the L3 evidence campaign is done:
  - Cities: London (UK) + Dallas-Fort Worth (US). Alternative to DFW: Northern
    Virginia (cross-state DC/VA/MD governance - richer but more complex).
  - Many postcodes/ZIPs per city: search by postcode/ZIP, compare by statistical
    area (UK LSOA/MSOA, US census tract). ADR needed.
  - Same 6-8 factors in both cities; show "not available" where data is missing.
  - Sequence: London end to end first, then Dallas as the test of the
    country-adapter abstraction.
  - Canada/India out of scope for now.
  - Before adding any feature, ask: "Does this teach or show a system design skill?"
- Rentals only. Monetization undecided.
- Validation: skipped by choice - learning/portfolio project first. Lightweight
  signals only: one Reddit question post, site analytics, "notify me" email signup.
  Revisit business case only if real usage appears.
- Differentiator: "neighborhood twin" - match the user's real US neighborhood (DFW
  data) to similar areas in London.
- Legal: no politics/religion scoring, no demographic breakdowns (Fair Housing);
  places of worship only as neutral amenities. NO SCRAPING (99acres, MagicBricks,
  Housing.com, Rightmove etc.) - link out to listings or use partner APIs; prices only
  from official, licensed or user-submitted sources. Not legal advice - verify
  before launch.

## Governance (core requirement - reason for two countries)
- System applies each jurisdiction's rules on: (1) what data can be shown,
  (2) how it's shown (e.g. crime as raw figures + source, required disclaimers),
  (3) data licence terms (e.g. UK Open Government Licence attribution,
  non-commercial limits), (4) user personal-data handling.
- Jurisdiction rule: PROPERTY jurisdiction decides what's displayed and how;
  USER location decides personal-data handling (e.g. UK GDPR, Texas TDPSA - which
  can reach businesses outside Texas). ADR needed.
- Built-in tests of the design: London's many boroughs (separate local authorities);
  DFW's many cities, counties and school districts; US federal + state layers.
- Default: FAIL CLOSED - a jurisdiction with no rules file (or a missing rule) gets
  the strictest rule set. ADR needed.
- Testing: synthetic jurisdictions instead of extra cities - test-minimal,
  test-strict, test-missing (must fail closed).

## Data sources
- UK (London): police.uk, Ofsted/DfE, ONS rents, HM Land Registry, Environment
  Agency flood, DEFRA air, TfL API / London Datastore / Bus Open Data, VOA council
  tax, OpenStreetMap POIs.
- US (Dallas-Fort Worth): Census ACS (rent, commute - no demographic breakdowns
  shown), FBI Crime Data Explorer + city open-data portals, NCES + Texas school
  report cards, HUD Fair Market Rents, EPA AirNow, FEMA flood maps, GTFS transit
  feeds, OpenStreetMap POIs. Fair Housing applies.
- Later: Canada (CMHC rental data down to census tract; schools/crime fragmented);
  India (CPCB AQI API, RBI house price index city-level, mostly resident-reported).

## Honest assessment (agreed)
Weak as a venture business (one-time use, small policy-driven market, free AI and
diaspora groups compete). Strong as a system design vehicle: real messy data,
unreliable external APIs, read-heavy, geospatial, freshness, multi-jurisdiction
governance - caching/queues/circuit breakers/policy enforcement are genuinely needed.
Known gap: few writes, no real-time (see future extensions).

## My goal
Staff Engineer or Engineering Manager portfolio piece + system design learning
project (track not yet decided). I build with Claude Code: I own the requirements,
design doc, ADRs, capacity estimates and failure scenarios; Claude Code implements;
I review all infra code line by line. Claude's role in chat: tough reviewer / mock
interviewer / explainer - NOT author of my design work. Be brutally honest, no
sugar-coating. Separately: practice classic system design problems (rate limiter,
URL shortener, news feed, chat) on paper for interview breadth.

## Process (iterative, not waterfall)
1. Requirements (personas, use cases, MVP scope, non-functional targets)
2. System design doc (capacity estimates, architecture, data model, APIs, failure
   modes, governance layer, L1/L3 modes) - get it reviewed
3. ADRs - first batch here, then written whenever a decision is made
4. Walking skeleton - deployed to L1 in week one with CI, one test, basic metrics
5. Build in slices: build -> test -> deploy -> observe (design doc stays living)
6. L3 evidence campaign (repeatable, ~1/month while AWS credits last)
7. Fallback to L1 (runbook)
8. Write-up: README, case study/blog post, interview stories
Rule: if 3+ weeks pass without deploying anything, I'm over-planning.
Rough time (part time): phases 1-3 = 2-3 weeks; 4-5 = 4-8 weeks; 6-8 = 3-4 weekends.

## Architecture (designed for 100x, built small)
- Read path: users -> edge gateway (CDN + inbound rate limiting) -> report API
  (modular monolith) -> governance layer -> Redis cache -> Postgres read replica
  (PostGIS).
- Write path: scheduler -> job queue (retries, DLQ, idempotent jobs) -> source
  workers (per-provider outbound rate limits, circuit breakers, serve stale data
  with "as of" date) -> Postgres primary -> replicates to read replica.
- Country adapters: adding a country = new adapter + rules file, no core changes.
- Governance layer: every data field tagged (category, sensitivity, source, licence,
  attribution); per-jurisdiction rules as versioned config (YAML/JSON first; ADR on
  whether a policy engine like OPA is worth it); enforced centrally in the API layer
  before any response leaves; automated tests fail the build on violations
  (e.g. demographic field in a US response); audit log of rule version per response.
- Observability: tracing, metrics, logs, SLOs incl. data-freshness SLO.
- One codebase, two deployment modes via config (separate read/write DB clients,
  cache interface, queue interface):
  - L1 (always on): single Postgres, small/free cache, Postgres-based queue (e.g.
    pg-boss), cron workers. Rate limiting, circuit breakers, governance on in code.
  - L3 (temporary): primary + read replica, dedicated Redis, worker fleet.
- Multi-region: design doc only, not built.
- Future extensions (design doc only, to cover the write/real-time gap): resident
  reviews + user-reported rents (moderation queue, abuse filtering); saved areas
  with change alerts (event-driven fan-out, no duplicate alerts); admin
  pipeline-status page (live source freshness/failures).

## Hosting plan
- L1 always on: Vercel Hobby + Supabase Free + Grafana Cloud Free (~$1-2/month,
  domain only). Watch: Supabase Free pauses after 7 days idle and caps the DB at
  500 MB - London + DFW data may exceed it; estimate data volume early and consider
  raw files in object storage. MapTiler free is non-commercial with hard limits.
  Reliable launch level (Vercel Pro + Supabase Pro + maps) ~ $75-90/month if needed.
- L3 campaigns: AWS (new-account credits $100 + up to $100 more; Free plan closes
  after 6 months or when credits run out; upgrading to Paid within 6 months keeps
  credits, if needed for blocked services like replicas/ElastiCache). Built and
  destroyed with Terraform. Compare self-managed Postgres replication on EC2 vs RDS
  managed replicas (ADR). Day one: budgets/billing alerts, tag all resources,
  terraform destroy after each campaign, verify billing. Plan campaigns within the
  6-month window.

## L3 evidence campaign (predict first, then test)
1. Baseline: L1 under rising load until it breaks
2. Add caching: before/after latency, DB load, cache hit rate
3. Add read replica: read scaling, replica lag
4. Upstream failure (Toxiproxy): circuit breaker, stale-with-date fallback
5. DB failover drill: recovery time, user impact, data loss
6. Rate-limit flood: bot blocked, real users fine
7. Queue backlog + worker kills: retries, idempotency, DLQ
Load target = my own capacity estimate x2. Evidence (export before teardown - Grafana
free keeps 14 days): k6 HTML reports, dashboard screenshots + JSON, sample traces,
failover screen recording, one write-up per experiment, campaign cost report.
Store in /evidence. Fallback runbook: export evidence -> dump/restore DB to L1
(check 500 MB cap) -> switch config to L1 + smoke test -> terraform destroy ->
verify billing.

## ADR backlog (known so far)
- Search unit vs comparison unit (postcode/ZIP vs LSOA/census tract)
- Jurisdiction resolution (property vs user location)
- Governance default (fail closed)
- Rules as config vs policy engine (OPA)
- Modular monolith vs microservices
- Postgres-based queue vs Redis/Kafka
- Self-managed replication (EC2) vs managed (RDS)
- Hosting split (L1 free tiers vs L3 AWS campaigns)
- Where raw data lives (DB vs object storage)

## Next step (my job)
Write the requirements draft: personas, use cases, MVP scope (London + DFW, 6-8
factors), non-functional targets (latency, freshness, availability), governance
requirements. Then ask Claude to review it like a Staff-level interview panel,
brutally honest.