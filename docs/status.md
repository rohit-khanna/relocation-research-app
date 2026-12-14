# Status

Tracks pending work on the project docs. Move items to Done as they land.

## Spikes
- [ ] Data spike for the 8 factors in London: official source, area level, update
      frequency, licence. Rent and schools first. Results go into the Factors table.
- [ ] Later: check each factor exists per census tract in DFW.

## Open questions
- [ ] Check TfL API key, rate limit and licence terms on the TfL API documentation page.
- [ ] Do Montessori and early years settings count as schools? This overlaps with
      the removed nursery factor.
- [ ] Universities: which source, later.
- [ ] Check that a 1-bed flat is allowed for Arjun's family of 4 under UK rules.

## requirements.md sections still empty
- [ ] Factors (6-8)
- [ ] Non-functional requirements: latency, data freshness, availability, capacity
- [ ] Governance: what data can be shown, how data is shown, data licence terms,
      personal data handling
- [ ] Open questions
- [ ] Remove template comments from filled sections.

## Done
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
