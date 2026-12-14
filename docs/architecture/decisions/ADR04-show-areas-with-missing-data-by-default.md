# ADR04: Show Areas with Missing Data by Default

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

Not every area has data for every factor. When a filter is applied to a factor that an area has no value for, the app must decide whether to show or hide that area. vision.md says to show "not available" when data is missing.

## Decision

Areas with missing data for a filtered factor are shown by default. Each missing factor is clearly marked on the area, for example "Crime data not available". A toggle "Hide areas with missing data", off by default, lets the user remove them. The app always shows a count of areas with missing data and which factor is missing.

Reasons:
- Good areas are not hidden just because a source has a gap.
- The user sees the gap and decides, which matches vision.md ("not available" when data is missing).

## Alternatives Considered

### Hide areas with missing data by default

- Pros: every area in the results is backed by data for all filtered factors.
- Cons: suitable areas can be hidden only because of a data gap, and the user may not notice.
- Rejected because: hiding data gaps by default goes against showing "not available" and lets the user miss good areas.

## Consequences

- Results can include areas that may not meet a filter. The "not available" mark must be clear enough that users do not miss it.
- The filter results need to report counts of areas with missing data, per factor.
- The toggle state is part of the filters, so it is included in the shared deep link (UC-4) and in the cache key (ADR03).
