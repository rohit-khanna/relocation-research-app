# ADR02: Precomputed Commute Times to Fixed Hubs

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

Commute is a must-pass filter for the primary personas (for example Kunal: 60 min max to Canary Wharf). ADR01 makes commute a threshold filter across all areas in a city, about 5,000 LSOAs in London.

Commute time depends on the user's destination, so it cannot be stored per area alone. Calculating it live for every area on every search would mean many routing calls to an external service for each request.

## Decision

For the MVP, precompute public transport travel times from each statistical area to a short, fixed list of employment hubs (for example Canary Wharf, the City, King's Cross, Westminster). The user picks a hub, and the commute filter becomes a lookup.

Times are measured from the centre of each area, not door to door. The time-of-day assumption is shown next to the value, like a source and date.

Reasons:
- Fast and cacheable. No external API is called while the user searches.
- Fits the cheap always-on mode (L1).
- Canary Wharf, the primary persona's office, would be a hub anyway.

## Alternatives Considered

### Isochrone per search

The user enters any office address. One routing call returns the area reachable within X minutes, and the app finds which statistical areas fall inside it.

- Pros: works for any address, so it is accurate for each user.
- Cons: depends on an external API at search time (rate limits, cost, outages). Each new address is a cache miss and needs a fallback.
- Rejected because: deferred, not ruled out. It is a good later step for practising unreliable external APIs, caching and fallbacks.

## Consequences

- Users whose office is not near a hub get an approximate commute time.
- Data volume stays small: areas x hubs, for example 5,000 x 8 = 40,000 values for London.
- Still open: the hub list for each city, the time-of-day assumption (for example the morning peak), the routing data source, and how often to recompute.
