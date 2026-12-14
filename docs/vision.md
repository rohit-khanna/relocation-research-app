# Vision

## Problem
Families who move for work must research neighborhoods in a country they do not know.
Data on schools, crime, transit, rent and environment is spread across many sources,
uses different formats, and is often out of date.

## Target user
H-1B families leaving the US. Long-term destinations: UK, Canada, and returning to India.

## What the app does
A web app to research and compare neighborhoods. Every data point shows its source and
date. No login is needed to see reports.

## Project goals
1. Staff Engineer / Engineering Manager portfolio piece.
2. System design learning: messy data, unreliable external APIs, read-heavy traffic,
   geospatial queries, data freshness, and multi-jurisdiction governance.

Business value is not a goal for now. Revisit only if real usage appears.

## Scope (frozen until the L3 evidence campaign is done)
- Cities: London (UK) first, end to end. Then Dallas-Fort Worth (US) to test the
  country-adapter design.
- Search by postcode/ZIP, or filter areas by factor thresholds (e.g. commute, rent,
  crime). Results are not ranked or scored. User-weighted ranking is a later candidate.
  Compare by statistical area (UK LSOA/MSOA, US census tract).
- The same 6-8 factors in both cities. Show "not available" when data is missing.
- Rentals only.
- Rule for new features: "Does this teach or show a system design skill?"

## Out of scope
- Canada and India.
- Buying property.
- Scraping any listing site. Link out to listings or use partner APIs.
- Business validation beyond light signals (one Reddit post, site analytics,
  "notify me" email signup).

## Principles
- **Source and date on every data point.**
- **Governance per jurisdiction.** The property's jurisdiction decides what data is
  shown and how. The user's location decides how personal data is handled.
- **Fail closed.** A jurisdiction with no rules, or a missing rule, gets the strictest
  rule set.
- **Fair and legal.** No politics or religion scoring. No demographic breakdowns
  (Fair Housing). Places of worship appear only as neutral amenities. Prices come only
  from official, licensed or user-submitted sources.
- **Designed for 100x, built small.** Cheap always-on mode (L1), plus short-lived
  scaled-up campaigns (L3) that produce evidence.
