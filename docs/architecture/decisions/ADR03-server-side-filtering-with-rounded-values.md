# ADR03: Server-Side Filtering with Rounded Filter Values

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

ADR01 makes search a set of threshold filters across all areas in a city, about 5,000 LSOAs in London. ADR02 makes commute a lookup against precomputed values. We need to decide where filtering runs and how to keep repeated searches cheap.

## Decision

Filtering runs on the server. Filter values are rounded to fixed steps (for example rent in £100 steps, commute in 15 min steps), so the same filter combination comes up often and its results can be cached.

Reasons:
- Learning value: it exercises read-heavy traffic and caching, a core project goal.
- Room to grow: fits the "designed for 100x, built small" principle as factors, hubs and cities are added.
- Results can be cached and shared between users who pick the same filters.
- Fits the cheap always-on mode (L1).

### Flow

```mermaid
flowchart LR
    B[Browser: round filter values] --> S[Server: check filters, build cache key]
    S --> C{In cache?}
    C -->|Hit| R[Send results]
    C -->|Miss| D[(Database: query all areas)]
    D --> W[Save results in cache]
    W --> R
    R --> B
```

## Alternatives Considered

### Client-side filtering

The server sends all area data for a city to the browser once (for London, about 5,000 LSOAs x (7 factors + commute to about 8 hubs), roughly 100 KB compressed; estimate, not measured). The browser does all filtering.

- Pros:
  - Instant results while the user changes filters.
  - Very cheap: the data can be a static file on a CDN.
  - No rounding of filter values needed.
  - Simpler to build for one city of this size.
- Cons:
  - Teaches little about servers, caching and read-heavy traffic.
  - Slower first load on weak mobile connections, before anything is shown.
  - The browser may keep an old copy of the file and show stale values.
  - No server-side view of which filters people use.
  - The download grows with more factors, hubs, years of data or finer areas.
  - One file per city to build and keep up to date.
  - Moving to the server later means reworking filtering, shared links and caching.
  - Paid or commercial data sources may not allow sending the full dataset to users. To be checked in the data spike.
- Not a con: governance. Per-jurisdiction rules can be applied when the file is built.
- Rejected because: the simplicity gain is small next to the loss of learning value and room to grow.

### Both, behind a feature flag

- Pros: allows comparing the two approaches.
- Cons: two filtering paths to build, test and keep consistent. Turning on the client path sends the full dataset, which undoes the data control of the server path.
- Rejected because: speculative. A comparison can be run later as a separate experiment (for example in an L3 campaign) with its own ADR.

## Consequences

- Users cannot set exact values, only values on the fixed steps.
- The step size for each factor must be chosen and listed with the Factors.
- Each filter change needs a request to the server.
- Licence terms for each source are to be checked in the data spike. If a source does not allow sharing the full dataset, that adds a reason for this decision.
