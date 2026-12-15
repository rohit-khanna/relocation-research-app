# Status

Tracks pending work by phase. Move items to Done as they land.

## 1. Requirements (now)
- [ ] Open questions section in requirements.md
- [ ] Remove template comments from filled sections.
- [ ] Do Montessori and early years settings count as schools? This overlaps with the removed nursery factor.
- [ ] Check that a 1-bed flat is allowed for Arjun's family of 4 under UK rules.

## 2. Design
Do these in order.
- [ ] Tech stack: language, framework, database, cache, and L1/L3 hosting. Record as an ADR. The handoff document suggests Vercel, Supabase, Grafana and AWS.
- [ ] HLD (High-Level Design) and architecture diagram: read path, import jobs, governance check, cache, what runs on L1 and on L3, failure modes.
- [ ] Data model: tables and relationships.
- [ ] API design: endpoints for search, report and compare.
- [ ] LLD (Low-Level Design): details for each part, including:
  - [ ] Overture Maps: confirm the exact attribution text to show (GOV-13).
  - [ ] Area report: store a ready-made report per area, or build it on each request from stored factor values.
  - [ ] Caching strategy for search results: where the cache lives, the TTL (Time To Live), clearing the cache after each import, and caching "no areas found" as a valid response (negative caching).
  - [ ] Governance check: run it before saving to the cache (faster, but every rule change must clear the cache) or after reading from it (always correct, small cost). Fail closed points to after (ADR09).
- [ ] Design review: get the design reviewed before building.

## 3. Implement
- [ ] Walking skeleton: deploy to L1 with CI (Continuous Integration), one test and basic metrics.
- [ ] Overture Maps: choose the confidence threshold, map the 6 amenity types to Overture categories, confirm the release frequency, and compare supermarket counts per MSOA with ONS once (ADR06).
- [ ] Compare Overture parks with OS Open Greenspace for a few London boroughs once (ADR07).

## 4. Later (post-MVP)
- [ ] "Notify me" email signup: consent checkbox, double opt-in, unsubscribe link, retention limit, data requests, email service agreement, spam protection.
- [ ] Flood risk factor: include surface water risk as well as rivers and sea?
- [ ] Ofsted inspection outcomes for schools. Fields to show are already decided (requirements.md, Spike findings).
- [ ] Universities: which source.
- [ ] Check NHS data as an official source or check for GP surgeries, pharmacies and hospitals.
- [ ] DFW: check each factor exists per census tract.

## Done
- [x] ADR08: property jurisdiction decides display, UK GDPR for all users in the MVP.
- [x] ADR09: fail closed governance rules.
- [x] Governance requirements GOV-1 to GOV-20: basic model, what data can be shown, how data is shown, licence terms, personal data handling.
- [x] Non-functional requirements NFR-1 to NFR-9: latency, data freshness, availability, capacity.
- [x] TfL licence checked: based on OGL v2.0, stored travel times allowed, attribution and 500 calls per minute (requirements.md, Spike findings).
- [x] Licences confirmed for Rent (PIPR), postcode lookup and Air quality (LAEI).
- [x] ADR07: Overture Places for parks. Ofsted moved to post-MVP. The 7 MVP factors now use 6 sources.
- [x] Schools licence confirmed: GIAS and Ofsted, OGL v3.0.
- [x] Flood risk moved to post-MVP. MVP has 7 factors.
- [x] ADR06: Overture Maps for groceries and amenities.
- [x] Schools: Ofsted fields to show decided (requirements.md, Factors).
- [x] references.md: full forms of all abbreviations.
- [x] ADR05: rent filter uses the borough average rent (ONS PIPR).
- [x] London data spike, first pass: Factors table and findings in requirements.md.
- [x] requirements.md: UC-5 in MVP, "notify me" Out, UC-4 deep link with current data, nursery removed (8 factors, childcare gap in Out), DFW area "later", schools one category with phase, UC-1 missing data per ADR04.
- [x] ADR01: postcode lookup and threshold filters, no ranking.
- [x] ADR02: precomputed commute to fixed hubs.
- [x] ADR02: 6 London hubs, weekday morning peak, TfL Journey Planner API, monthly recompute.
- [x] ADR03: server-side filtering with rounded filter values.
- [x] ADR04: show areas with missing data by default, marked "not available", with a hide toggle.
- [x] vision.md scope updated for filters.
- [x] Use cases UC-1 to UC-6 drafted.
- [x] MVP scope and Cities drafted.
- [x] Persona fixes: approximate commute note, school nearby, Arjun rent range and heading, Meera social media links.
