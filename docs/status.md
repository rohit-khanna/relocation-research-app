# Status

Tracks pending work on the project docs. Move items to Done as they land.

## Spikes
- [ ] Overture Maps: choose the confidence threshold, map the 6 amenity types to
      Overture categories, confirm the release frequency, and compare supermarket
      counts per MSOA with ONS once (ADR06).
- [ ] Check NHS data as an official source or check for GP surgeries, pharmacies and
      hospitals.
- [ ] London data spike, follow-up: open each source page and confirm every
      "(to confirm)" in the Factors table, mainly licences.
- [ ] Later: check each factor exists per census tract in DFW.

## Open questions
- [ ] Check TfL API key, rate limit and licence terms on the TfL API documentation page.
- [ ] Do Montessori and early years settings count as schools? This overlaps with
      the removed nursery factor.
- [ ] Universities: which source, later.
- [ ] Check that a 1-bed flat is allowed for Arjun's family of 4 under UK rules.

## requirements.md sections still empty
- [ ] Non-functional requirements: latency, data freshness, availability, capacity
- [ ] Governance: what data can be shown, how data is shown, data licence terms,
      personal data handling
- [ ] Open questions
- [ ] Remove template comments from filled sections.

## Post-MVP
- [ ] Flood risk factor: include surface water risk as well as rivers and sea?

## Done
- [x] Flood risk moved to post-MVP. MVP has 7 factors.
- [x] ADR06: Overture Maps for groceries and amenities.
- [x] Schools: Ofsted fields to show decided (requirements.md, Factors).
- [x] references.md: full forms of all abbreviations.
- [x] ADR05: rent filter uses the borough average rent (ONS PIPR).
- [x] London data spike, first pass: Factors table and findings in requirements.md.
- [x] requirements.md: UC-5 in MVP, "notify me" Out, UC-4 deep link with current
      data, nursery removed (8 factors, childcare gap in Out), DFW area "later",
      schools one category with phase, UC-1 missing data per ADR04.
- [x] ADR01: postcode lookup and threshold filters, no ranking.
- [x] ADR02: precomputed commute to fixed hubs.
- [x] ADR02: 6 London hubs, weekday morning peak, TfL Journey Planner API, monthly recompute.
- [x] ADR03: server-side filtering with rounded filter values.
- [x] ADR04: show areas with missing data by default, marked "not available", with a hide toggle.
- [x] vision.md scope updated for filters.
- [x] Use cases UC-1 to UC-6 drafted.
- [x] MVP scope and Cities drafted.
- [x] Persona fixes: approximate commute note, school nearby, Arjun rent range and
      heading, Meera social media links.
