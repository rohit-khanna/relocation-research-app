# ADR06: Overture Maps for Groceries and Amenities

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

"Groceries and amenities" is one of the 8 factors. Meera needs groceries and everyday places within walking distance, so we need exact locations, not only counts per large area.

The amenities in scope are: groceries (supermarkets and grocery shops), malls, GP surgeries, pharmacies, libraries and hospitals.

The London data spike found no single official source that covers all of these at small-area level. ONS publishes chain supermarket counts per MSOA (built from Geolytix data, as at August 2023), and counts of GP surgeries, pharmacies and libraries only per borough or town.

## Decision

Use Overture Maps Places for all groceries and amenities. Import the London places for the categories in scope, drop places with a low confidence score, and refresh with each Overture release.

Reasons:
- One source covers all the amenities in scope, with exact locations, so "within walking distance" can be shown.
- Permissive licence: CDLA Permissive 2.0 (Apache 2.0 for Foursquare records). No share-alike rule.
- Regular releases keep the "as of" date recent.

### Flow

```mermaid
flowchart LR
    O[New Overture release] --> D[Download London places]
    D --> K[Keep categories in scope, including parks from ADR07]
    K --> C[Drop low confidence places]
    C --> S[(Store places with source and release date)]
```

## Alternatives Considered

### OpenStreetMap

- Pros: exact locations for all amenity types, large community, frequent updates.
- Cons: ODbL is share-alike. A public database built from it must also be shared under ODbL.
- Rejected because: the share-alike rule adds a governance burden that Overture does not have.

### Geolytix supermarket retail points

- Pros: exact locations of chain supermarkets, updated about every 3 months, validated in published research.
- Cons: chain supermarkets only, no other amenities. The data carries a "© Geolytix" copyright notice and its licence terms could not be found. Unknown licence means we cannot show it (fail closed).
- Rejected because: licence unclear and coverage too narrow.

### ONS wellbeing datasets

- Pros: official, ready-made counts. Chain supermarkets per MSOA; GP surgeries, pharmacies, libraries and more per borough or town.
- Cons: coarse areas (MSOA at best), one-off releases (supermarkets as at August 2023), no exact locations. Supermarket counts come from Geolytix, so coverage is chain supermarkets only.
- Rejected because: too coarse for "within walking distance". Kept as a quality check (see Consequences).

## Consequences

- Overture is not official data. Quality varies: some places may be closed, duplicated or in the wrong category. The confidence threshold must be chosen and written down.
- Once, in the spike follow-up, compare Overture supermarket counts per MSOA with the ONS counts as a quality check.
- Overture changes its schema at times (for example the category field was replaced in September 2026). The import job must pin the release version and be checked against release notes.
- The download covers the whole world, so the import must filter to London.
- Attribution must name Overture Maps, and include the Apache 2.0 licence for Foursquare records.
- Not yet researched: NHS data as an official check for GP surgeries, pharmacies and hospitals.
