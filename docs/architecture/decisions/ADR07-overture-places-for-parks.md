# ADR07: Overture Places for Parks

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

Parks is one of the 7 MVP factors. Meera wants a park within walking distance. The London data spike listed two sources for parks: ONS access to gardens and public green space, and OS Open Greenspace. Together with the other factors, this made 8 sources for the MVP.

We want fewer sources to build and maintain. ADR06 already imports Overture Maps Places for groceries and amenities, so parks could come from the same import.

Overture has parks in two themes. The Places theme is licensed CDLA Permissive 2.0 (Apache 2.0 for Foursquare records). The Base theme (`land_use`, with park polygons) comes from OpenStreetMap and is licensed ODbL, which ADR06 rejected for its share-alike rule.

## Decision

Use Overture Maps Places with `basic_category = park` for the parks factor, in the same import as ADR06. Use only the Places theme, never the Base theme `land_use`.

Reasons:
- One source and one import job for groceries, amenities and parks.
- Same permissive licence as ADR06, no share-alike rule.
- A check on release 2026-11-18.0 found the main London parks (for example Hyde Park, Clapham Common, Hampstead Heath, Victoria Park, Brockwell Park, Finsbury Park).

Check on release 2026-11-18.0 (London bounding box, which is a little larger than Greater London):
- 4,001 places with `basic_category = park`, 3,214 with confidence 0.7 or more.
- In a random sample of 40 at confidence 0.7 or more, about 6 were not parks (a cemetery, a zoo, a farm, a golf centre, a car park, a coach park).
- Names that show non-parks: 42 "retail park", "business park" or similar, 42 "car park" or "station". Confidence does not remove these: "Lakeside Retail Park" has 0.98.
- 437 places share a name with another park place (duplicates, or parts of one park such as a pond or a parkrun).

## Alternatives Considered

### OS Open Greenspace

- Pros: official, OGL, park polygons with access points, so distance to the nearest entrance is accurate. Updated in April and October.
- Cons: one more source, format and import job.
- Rejected because: we chose fewer sources over better park shapes. It is the fallback if Overture parks fail the quality check.

### ONS access to gardens and public green space

- Pros: official, ready-made distance to the nearest park per LSOA.
- Cons: one-off release (April 2020 edition), licence not confirmed, one more source.
- Rejected because: old data and one more source.

### Overture Base theme `land_use`

- Pros: park polygons, same download as Overture.
- Cons: comes from OpenStreetMap, licensed ODbL (share-alike).
- Rejected because: same reason as OpenStreetMap in ADR06.

## Consequences

- Parks are points, not shapes. A large park has one point, often in its middle, so a home next to the edge of a large park may look far from it. The "park nearby" distance must allow for this.
- The import must clean park places: drop names that show a non-park (for example "retail park", "business park", "car park"), use the confidence threshold from ADR06, and merge places with the same name that are close together.
- Parks share the ADR06 follow-up work: confidence threshold, release pinning and attribution.
- Follow-up: compare Overture parks with OS Open Greenspace for a few London boroughs once. If too many parks are missing or wrong, switch to OS Open Greenspace with a new ADR.
