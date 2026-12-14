# ADR01: Postcode Lookup and Threshold Filters for Search

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

The vision scoped search to "search by postcode/ZIP". The personas need more than that:

- Kunal has no feel for London areas, so he cannot pick a postcode to look up.
- Arjun needs an answer in one or two sittings and cannot check areas one by one.

Both need discovery: "show me areas within 60 min of my office, under my rent budget, with low crime". Postcode lookup is still needed to check a single area, for example from a listing, and to open a shared report.

Any way of scoring or ranking areas also touches governance. An app-made score is a judgement about an area, and ranking areas by crime can look like steering under US Fair Housing rules.

## Decision

Support two entry points for the MVP:

1. **Postcode lookup:** postcode or ZIP, then statistical area, then report.
2. **Threshold filters:** the user sets limits per factor (for example commute 60 min or less, rent £2,200 or less). The result is the list of areas that pass.

Results are not ranked or scored. Each area shows raw values with source and date.

Reasons:
- The filters cover the discovery need of both primary personas.
- Filters on raw values make no judgement of their own, so the governance risk is low.
- Both entry points read the same area-level data, so the extra cost is small.

### Flow

```mermaid
flowchart LR
    U[User] --> P[Enter postcode]
    U --> F[Set filters]
    P --> A[Find the statistical area]
    A --> R[Area report]
    F --> L[List of areas that pass, not ranked]
    L --> R
    D[(Area data with source and date)] --> A
    D --> L
```

## Alternatives Considered

### Postcode lookup only

- Pros: smallest scope, matches the original vision.
- Cons: does not serve users who do not know the city.
- Rejected because: it misses the main need of Kunal and Arjun.

### Ranking with user-set weights

The user sets how much each factor matters (for example with a settings panel), and areas are sorted by a weighted score.

- Pros: matches how Kunal ranks his priorities. The user, not the app, owns the judgement.
- Cons: needs a normalization method (a hidden judgement), a rule for missing data, and a per-area explanation of the score. Ranking by crime raises Fair Housing concerns in US jurisdictions.
- Rejected because: deferred, not ruled out. It can be added after filters and reuse the same area dataset.

## Consequences

- `docs/vision.md` scope is updated to include threshold filters.
- Commute needs to be filterable per area. See ADR02.
- Still open: where filtering runs (browser or server), and whether an area with missing data passes or fails a filter.
- User-weighted ranking is a later candidate. It will need its own ADR covering normalization, missing data and per-jurisdiction governance.
