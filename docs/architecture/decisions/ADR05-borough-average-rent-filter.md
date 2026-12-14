# ADR05: Borough Average Rent as the Rent Filter

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

Rent is a must-pass filter for the primary personas (Kunal: about £2,200/month for 2 beds; Arjun: £1,500 to £1,800/month for 1 or 2 beds). ADR01 makes it a threshold filter across all LSOAs.

The London data spike found no official rent data per LSOA or MSOA. The ONS Price Index of Private Rents (PIPR) gives monthly rent per borough (local authority), by number of bedrooms. Finer data, per postcode district, exists only as ad hoc ONS releases.

## Decision

The rent filter uses the borough average rent from ONS PIPR. The user picks a number of bedrooms and a maximum rent. Each LSOA takes the average rent of its borough for that bedroom count.

The value is always labelled with its area level, for example "Borough average, 2-bed: £2,150 (ONS, as of Nov 2026)". Next to it, the report points to real listings (UC-6) for actual rents in the area.

Reasons:
- One official source, updated monthly, with bedroom breakdowns.
- Simple to build and to keep up to date.
- The area level is already shown on every value, so the user can see the value is a borough average.

## Alternatives Considered

### Postcode district rent

Use the ad hoc ONS releases on the London private rental market, which give rents per postcode district, and map postcode districts to LSOAs.

- Pros:
  - Much finer than borough level, so it shows rent differences inside a borough.
  - Official ONS data.
- Cons:
  - Ad hoc releases made on request, not a regular series. They may stop.
  - Postcode districts do not line up with LSOAs, so the mapping is approximate.
  - Small samples in some districts. Licence not yet confirmed.
- Rejected because: not reliable enough as a regular source for the MVP. Later candidate if ONS keeps publishing it.

### No rent filter

Show the borough average in the report as information only, and rely on the listings link (UC-6) for real rents.

- Pros:
  - Simplest option.
  - Avoids filtering areas on a coarse average.
- Cons:
  - Removes a must-pass filter for both primary personas (Kunal and Arjun).
- Rejected because: rent is a core filter for the primary personas.

## Consequences

- The rent filter is coarse: all LSOAs in a borough pass or fail together, even where rents vary a lot inside the borough (for example Tower Hamlets).
- Users must pick a number of bedrooms. The bedroom categories follow ONS PIPR (to confirm in the spike follow-up).
- Rent filter steps follow ADR03 (for example £100 steps).
- Revisit if finer official rent data becomes a regular series.
