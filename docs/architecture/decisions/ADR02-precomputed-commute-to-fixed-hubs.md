# ADR02: Precomputed Commute Times to Fixed Hubs

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

Commute is a must-pass filter for the primary personas (for example Kunal: 60 min max to Canary Wharf). ADR01 makes commute a threshold filter across all areas in a city, about 5,000 LSOAs in London.

Commute time depends on the user's destination, so it cannot be stored per area alone. Calculating it live for every area on every search would mean many routing calls to an external service for each request.

## Decision

For the MVP, precompute public transport travel times from each statistical area to a short, fixed list of employment hubs (for example Canary Wharf, the City, King's Cross, Westminster). The user picks a hub, and the commute filter becomes a lookup.

Times are measured from the centre of each area, not door to door. The time-of-day assumption is shown next to the value, like a source and date.

Details for London:
- **Hubs (6):** Canary Wharf, King's Cross, City (Bank), Westminster, Paddington, Stratford.
- **Time of day:** weekday morning peak, arriving by 09:00.
- **Routing source:** TfL Journey Planner API (Unified API), with a free app key for a higher rate limit. Calls run only in the batch job, never while users search.
- **Recompute:** monthly. About 5,000 areas x 6 hubs = 30,000 API calls, roughly 1 hour at about 500 requests per minute (estimate, to check in the data spike).

Reasons:
- Fast and cacheable. No external API is called while the user searches.
- Fits the cheap always-on mode (L1).
- Canary Wharf, the primary persona's office, would be a hub anyway.

### Flow

```mermaid
flowchart LR
    subgraph Batch["Monthly batch job"]
        J[Job] -->|about 30,000 calls| T[TfL Journey Planner API]
        T --> J
        J --> S[(Commute times: area x hub)]
    end
    subgraph Search["While the user searches"]
        U[User picks a hub and a time limit] --> Q[Server]
        Q -->|lookup only, no TfL call| S
    end
```

## Alternatives Considered

### Isochrone per search

The user enters any office address. One routing call returns the area reachable within X minutes, and the app finds which statistical areas fall inside it.

- Pros: works for any address, so it is accurate for each user.
- Cons: depends on an external API at search time (rate limits, cost, outages). Each new address is a cache miss and needs a fallback.
- Rejected because: deferred, not ruled out. It is a good later step for practising unreliable external APIs, caching and fallbacks.

### Own routing engine on downloaded timetables

Download TfL timetable data and OpenStreetMap, and compute travel times with an open-source routing engine (for example OpenTripPlanner).

- Pros: no API calls or rate limits, can be rerun at any time.
- Cons: much more setup and running cost. London rail timetable data is harder to get.
- Rejected because: the TfL API is simpler and the batch job runs only once a month.

## Consequences

- Users whose office is not near a hub get an approximate commute time.
- Data volume stays small: 5,000 areas x 6 hubs = 30,000 values for London.
- Commute values are at most about 1 month old, and the "as of" date is shown.
- The batch job depends on the TfL API. If a run fails, the last good values stay in use with their date.
- Still open: hubs, time of day and routing source for Dallas-Fort Worth.
