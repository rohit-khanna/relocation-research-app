# Requirements

See `vision.md` for intent and scope.

<!--
HOW TO USE THIS DOC
- Requirements say WHAT the system must do and HOW WELL. Not HOW it is built. "Report loads in under 1 s" is a requirement. "Use Redis" is a design decision (goes in an ADR).
- Every requirement should be testable. If you cannot write a test or a measurement for it, rewrite it.
- Give each requirement an ID (e.g. UC-1, NFR-3, GOV-2). Design docs, ADRs, OpenSpec specs and tests can then point back to it.
- Use MUST / SHOULD / MAY to show priority.
- Write numbers, not adjectives. "Fast", "reliable", "scalable" are not requirements.
- Delete these comments once a section is filled in.
-->

## Personas

### Primary persona: Kunal

Senior software engineer, 39 years, on an H-1B in the US. Moving to London by choice because US visa rules feel uncertain. New job in Canary Wharf. Family: spouse (can't work in the US on her visa, plans to work in the UK) and one child, age 6.

#### Goal

Leave the research with a shortlist of areas that are safe, have a primary school nearby, and fit his budget. Then go straight to actual rental listings in those areas.

#### Filters (must pass)

- Commute to Canary Wharf: 60 min max. Hybrid, ~3 days/week [guess]. Times are approximate: measured from the centre of the area to the hub, not door to door (ADR02).
- Rent: about £2,200/month for a 2-bed flat or house.

#### Priorities

1. Safety: burglary and street crime
2. Schools: a primary school nearby for a 6-year-old
3. Rent value within budget
4. Air quality
5. Equal weight: flood risk, commute, groceries and amenities, parks

#### Context

- Researches from the US before moving, on both laptop and phone.
- Timeline from offer to lease: unknown [assumption: 6 to 8 weeks].
- Spouse will spend the most time in the area, so daytime safety and amenities matter to her.

#### Pain

- Data is spread across many sites, and he compares it by hand.
- He pastes it into AI tools, but can't tell where the numbers came from or how old they are.
- He has no feel for London areas, and school admissions there depend on distance.

#### Trust

Wants government-backed data, crime especially, with sources. Values links to community groups for first-hand views.

#### Worst case

Overpays near Canary Wharf, or picks a cheap area that's poorly served by transit.

#### Product implications

- Listings: link out to rental sites, with pre-filtered deep links where possible. No scraping.
- Community groups (Facebook, Reddit): plain links only, no scores, kept separate from official data.

---

### Secondary persona: Meera (Kunal's spouse)

Early 30s, professional background in Sales & Marketing. Couldn't work in the US on her dependant visa, and plans to look for work in the UK once settled. Will spend most weekdays in the neighbourhood with their 6-year-old.

#### Goal

A neighbourhood where daily life is easy and safe for her and the child, without a car.

#### Needs (beyond Kunal's)

- Daytime safety on the walk to school, shops and parks.
- School and parks within walking distance.
- Groceries and everyday shops nearby.
- Reasonable transit to central London for her own future job search.

#### Pain

- Not in the research loop. Kunal sends links and screenshots.
- Can't judge an area from listing photos.

#### What she needs from the product

A shareable report she can open on her phone, with no login, that shows the same facts Kunal sees. Links to real social media groups for the area (for example Facebook, Reddit), where she can join and learn more. Links only: the app hosts no discussions.

---

### Primary persona: Arjun (urgent move)

Software engineer, 35 years, on an H-1B in the US. Laid off, with a 60-day grace period to leave or change status. Secured a UK job offer with visa sponsorship in week 4, so he has about 4 weeks left. Office King's Cross. Spouse and two children, ages 2 and 4.

#### Goal

Pick an area and sign a lease within days, from the US, without visiting.

#### Filters (must pass)

- Commute: max 90 mins.
- Rent: tight budget after the layoff, about £1,500 to £1,800/month for a 1 or 2-bed flat.

#### Context

- No time to research for weeks. Needs an answer in one or two sittings.
- Will likely sign sight unseen, or stay in short-term housing first.
- Money is tight: relocation costs, deposit, and possibly no relocation package.
- Needs childcare for the 2-year-old, and the 4-year-old is near UK school starting age.

#### Pain

- Under stress, too many sites and too many choices.
- Can't afford a wrong pick, but also can't afford to wait.
- Nursery places near home may have waiting lists, and childcare is expensive.

#### Worst case

Rushes into a lease in an area with no nursery or school place, or a long commute, because there was no time to check.

---

### Anti-personas (not building for)

- Buyers. Rentals only.
- Students and short-term movers, under 6 months.
- Estate agents or landlords marketing a property.
- Anyone wanting to filter areas by ethnicity, religion or demographics. This is out of scope by design (Fair Housing / governance).

## Use cases

| ID   | Use case                          | Actor        | MVP |
| ---- | --------------------------------- | ------------ | --- |
| UC-1 | Find areas with filters           | Kunal, Arjun | Yes |
| UC-2 | Look up an area by postcode       | Kunal        | Yes |
| UC-3 | View an area report               | All          | Yes |
| UC-4 | Share a report                    | Kunal, Meera | Yes |
| UC-5 | Compare areas side by side        | Kunal        | Yes |
| UC-6 | Go to rental listings for an area | Kunal, Arjun | Yes |

### UC-1: Find areas with filters

- **Actor:** Kunal (also Arjun)
- **Trigger:** Has a job offer and an office location, but does not know the city's areas.
- **Main flow:**
  1. Picks a city (London) and a commute hub (Canary Wharf).
  2. Sets limits, for example commute 60 min or less, rent £2,200 or less (2-bed), crime below a chosen level.
  3. Sees the list (and map) of areas that pass. No ranking, raw values only (ADR01).
  4. Opens an area's report (UC-3).
- **Alternate / error flows:**
  - No areas match: show which filter removed the most areas, so the user can relax it.
  - An area has no data for a filtered factor: show it by default, marked for example "Crime data not available". Show a count of such areas per factor. A toggle "Hide areas with missing data", off by default, removes them (ADR04).
  - Office is not near a hub: user picks the nearest hub, and the time is labelled as approximate (ADR02).
  - A factor's data is stale: still filter on it, and show the "as of" date.
  - The user does not select a filter: it is not applied, and no default value is added. The cache key leaves it out and lists filters in a fixed order (ADR03).
- **Result:** A shortlist of areas that pass every filter, each value with its source and date.

### UC-2: Look up an area by postcode

- **Actor:** Kunal
- **Trigger:** Saw a listing or heard of an area and wants to check it.
- **Main flow:**
  1. Enters a postcode.
  2. The system finds the statistical area (LSOA) for it.
  3. Opens the report for that area (UC-3).
- **Alternate / error flows:**
  - Postcode is not valid: show a clear message and an example of a valid format.
  - Postcode is valid but outside the supported cities: say which cities are covered.
  - Postcode lookup source is down: show a clear message and suggest trying later.
- **Result:** The report for the area that contains the postcode.

### UC-3: View an area report

- **Actor:** Kunal, Meera, Arjun
- **Trigger:** Opens an area from UC-1, UC-2 or a shared link (UC-4).
- **Main flow:**
  1. Sees each factor with its raw value, unit, source, "as of" date and area level (for example "borough level" when data is not available per LSOA).
  2. Sees commute times to the hubs.
  3. Sees links to community groups, kept apart from official data and not scored.
- **Alternate / error flows:**
  - No data for a factor: show "not available", never a blank or a guess.
  - Data is stale: show the value with its "as of" date.
  - A source is down: show the last known data with its date.
  - Governance rule missing for the jurisdiction: apply the strictest rule set (fail closed).
- **Result:** One page with all factors for the area and where each number came from.

### UC-4: Share a report

- **Actor:** Kunal (sends), Meera (opens)
- **Trigger:** Kunal wants Meera to see an area he is considering.
- **Main flow:**
  1. Kunal copies the report link. It is a deep link that holds the hub, filters and area.
  2. Meera opens it on her phone, without logging in.
  3. She sees the same facts Kunal sees.
- **Alternate / error flows:**
  - Data was updated after the link was shared: show current data, with "as of" dates.
  - Link points to an area that no longer exists (for example after an LSOA boundary change): show a clear message and a link to search.
- **Result:** Meera sees the report on her phone, readable without zooming.

### UC-5: Compare areas side by side

- **Actor:** Kunal
- **Trigger:** Has 2 to 4 areas on his shortlist.
- **Main flow:**
  1. Selects 2 to 4 areas.
  2. Sees their factors in one table, raw values with source and date. No winner is picked.
- **Alternate / error flows:**
  - An area is missing a factor: that cell shows "not available".
  - Areas have data from different dates: each cell shows its own date.
- **Result:** One table to compare the shortlist.

### UC-6: Go to rental listings for an area

- **Actor:** Kunal, Arjun
- **Trigger:** Has picked an area and wants to see real listings.
- **Main flow:**
  1. Clicks a listings link on the report.
  2. Lands on a rental site, pre-filtered by location, rent and bedrooms where the site supports it. No scraping.
- **Alternate / error flows:**
  - The rental site does not support pre-filtered links: link to the site's search for the nearest place name or postcode district.
  - Statistical areas do not match the site's place names: use the postcode district that covers most of the area.
- **Result:** The user is on a rental site, looking at listings for the area.

## MVP scope

<!--
The smallest version that proves the idea and the design. Be explicit about what is IN and what is OUT. Out-of-scope lists prevent scope creep.
-->

The MVP is London, end to end. Dallas-Fort Worth comes after London is done.

#### In

- Use cases UC-1 to UC-6.
- Search by postcode, and threshold filters with no ranking (ADR01).
- Commute times to fixed hubs, precomputed (ADR02).
- 7 factors (see Factors), with source, "as of" date and area level on every value. Flood risk is post-MVP.
- "Not available" shown when data is missing.
- Rentals only.
- Reports open without login, on laptop and phone.
- Governance rules per jurisdiction, failing closed, tested with the synthetic jurisdictions (test-minimal, test-strict, test-missing).
- Links out to rental sites and community groups. No scraping.

#### Out

- Ranking or scoring of areas, including user-weighted ranking (later candidate, ADR01).
- Commute from any address / isochrones (later candidate, ADR02).
- User accounts, saved searches, alerts.
- Buying property.
- Demographic data, and any scoring of politics or religion.
- Canada and India.
- "Notify me" email signup. It brings in personal data handling.
- Nursery and childcare as a factor. Known gap: Arjun's childcare need for his 2-year-old is not covered.
- Flood risk (post-MVP). Lowest priority for Kunal. Includes the open question of surface water flooding.
- Ofsted inspection outcomes for schools (post-MVP). The MVP shows schools from GIAS only, to keep the number of sources small.

### Cities

<!--
Which cities, in what order, and what "done" means for each city.
-->

#### 1. London (UK)

- **Area covered:** Greater London (32 boroughs and the City of London), about 5,000 LSOAs.
- **Hubs:** Canary Wharf, King's Cross, City (Bank), Westminster, Paddington, Stratford (ADR02).
- **Done when:**
  - Every valid Greater London postcode opens a report (UC-2).
  - Every LSOA has a value or "not available" for every factor.
  - Every shown value has a source, an "as of" date and an area level.
  - Filters work across all LSOAs for every hub (UC-1).
  - A shared report opens on a phone without login (UC-4).
  - UK governance rules are in place and the synthetic jurisdiction tests pass.
  - The app runs in the always-on mode (L1).

#### 2. Dallas-Fort Worth (US)

- **Purpose:** test the country-adapter design, not to serve a persona (no DFW persona yet).
- **Area covered:** later (which counties, for example the core four: Dallas, Tarrant, Collin, Denton). Unit of area: census tract.
- **Hubs:** to decide.
- **Done when:**
  - The same factors as London are shown, or "not available" where no US source exists.
  - All London "done" checks pass for DFW.
  - US governance rules (including Fair Housing) are in place.
  - Every change outside the US adapter that DFW needed is written down as a design finding.

### Factors

8 factors: safety, schools, rent, air quality, flood risk, commute, groceries and amenities, parks. Flood risk is post-MVP, so the MVP has 7.

- Schools is one category. Each school is shown with its phase (for example primary, secondary).
- Sources below are from the London data spike (first pass, desk research on 2026-12-14). "(to confirm)" means the source page was not checked directly. Links are in `references.md`. US sources: later (DFW spike).

| Factor                  | Unit of area                               | Source (UK)                                                                                          | Update frequency                                           | Licence                         |
| ----------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------- |
| Safety                  | LSOA (2021)                                | data.police.uk street-level crime                                                                    | Monthly                                                    | OGL v3.0                        |
| Schools                 | School location, mapped to LSOA            | DfE Get Information about Schools (phase, location). Ofsted inspection outcomes are post-MVP          | Daily                                                      | OGL v3.0                        |
| Rent                    | Borough (local authority), by bedrooms     | ONS Price Index of Private Rents (PIPR)                                                              | Monthly                                                    | OGL v3.0                        |
| Air quality             | 20 m grid, averaged to LSOA                | GLA London Atmospheric Emissions Inventory (LAEI 2022): annual mean NO2, PM2.5                       | About every 3 years (2016, 2019, 2022)                     | OGL v3.0                        |
| Flood risk (post-MVP)   | Flood risk polygons, share of LSOA at risk | Environment Agency Risk of Flooding from Rivers and Sea; surface water risk (to confirm)             | To confirm                                                 | OGL, attribution required       |
| Commute                 | LSOA centre to 6 hubs                      | TfL Journey Planner API (ADR02)                                                                      | Monthly                                                    | TfL transport data licence (based on OGL v2.0) |
| Groceries and amenities | Exact locations (points)                   | Overture Maps Places (ADR06): groceries, malls, GP surgeries, pharmacies, libraries, hospitals       | Each Overture release (about monthly, to confirm)          | CDLA Permissive 2.0; Apache 2.0 for Foursquare records |
| Parks                   | Exact locations (points)                   | Overture Maps Places (ADR07): `basic_category = park`                                                | Each Overture release (about monthly, to confirm)          | CDLA Permissive 2.0; Apache 2.0 for Foursquare records |

#### Spike findings

- **Rent is only available per borough, not per LSOA.** ONS PIPR gives borough level by bedrooms. Postcode district data exists only as ad hoc ONS releases. The rent filter uses the borough average (ADR05).
- **Schools have no single Ofsted grade any more.** Since 10 November 2025 Ofsted grades up to 8 areas on a 5-point scale, and safeguarding as met / not met. Post-MVP: in the MVP each school shows only its phase and location from GIAS. Decided for later: for each school nearby, show its phase, safeguarding (met / not met), the main new judgements (inclusion, curriculum and teaching, leadership and governance), the inspection date and a link to the full Ofsted report. Data comes directly from the official Ofsted and GIAS files, not a third-party API. New and old (single grade) judgements are never combined or ranked as one scale (ADR01).
- **Crime data is not official statistics.** data.police.uk says the figures are an indication only. The report should say so.
- **Parks use Overture Maps Places too (ADR07).** Places only, because the Overture Base theme comes from OpenStreetMap (ODbL). Parks are points, and the import must drop non-parks such as retail parks.
- **Groceries and amenities use Overture Maps (ADR06).** OpenStreetMap was rejected for its share-alike licence (ODbL), Geolytix for its unclear licence. ONS supermarket counts per MSOA are kept as a one-off quality check.
- **Commute data can be stored and shown (TfL transport data licence).** The licence is based on OGL v2.0 and allows us to copy, adapt and publish the data, also in our own app. The app must show "Powered by TfL Open Data" and "Contains OS data © Crown copyright and database rights 2016" and "Geomni UK Map data © and database rights [2019]". We must keep to 500 calls per minute per feed, follow TfL branding guidelines, and not suggest TfL endorses the app. If the licence ends, we must stop using the stored travel times. TfL can change the terms without notice, so check them before each recompute job goes live.
- **Air quality is modelled, not measured, and updates only every few years.** The "as of" date will often be 2 to 4 years old. The LAEI 2022 files were revised in May 2026, so use the May 2026 versions.
- **Postcode lookup (UC-2):** ONS Postcode Directory / National Statistics Postcode Lookup, quarterly. Licence OGL v3.0 (ONS geography licences page). It includes Royal Mail and OS data, so the app must show three lines: "Contains OS data © Crown copyright and database right [year]", "Contains Royal Mail data © Royal Mail copyright and database right [year]" and "Source: Office for National Statistics licensed under the Open Government Licence v.3.0". Northern Ireland postcodes (BT) need a separate licence for commercial use; London does not need them.

## Non-functional requirements

<!--
How WELL the system must work. Each one needs a number, a condition and a way to measure it. Format:
  NFR-1: <metric> MUST be <target> under <condition>, measured by <how>.
Example (generic): "NFR-1: p95 search response time MUST be under 500 ms at 50 requests/second, measured by k6 at the edge."
Tip: give separate targets for L1 (always-on, free tier) and L3 (campaign) where they differ.
-->

### Latency

Times are server response times only, not browser rendering. Warm targets apply on L1 at normal load and on L3 at 100x load. Cold start targets apply on L1 only, because free-tier hosting can be slow on the first request after an idle period. All targets are measured with k6.

| Request                     | p95, warm     | p95, cold start (L1 only) |
| --------------------------- | ------------- | ------------------------- |
| Area report (UC-2, UC-3)    | under 300 ms  | under 3 s                 |
| Filter search (UC-1)        | under 500 ms  | under 3 s                 |
| Compare areas (UC-5)        | under 800 ms  | under 3 s                 |

- NFR-1: p95 area report response time MUST be under 300 ms (warm) and under 3 s (cold start, L1), measured by k6.
- NFR-2: p95 filter search response time MUST be under 500 ms (warm) and under 3 s (cold start, L1), measured by k6.
- NFR-3: p95 compare response time MUST be under 800 ms (warm) and under 3 s (cold start, L1), measured by k6.

### Data freshness

One rule for all factors: import each new source release within 7 days of publication. Data is stale when it is older than 2 times its normal update cycle.

| Factor                     | Source updates                | Stale after                 |
| -------------------------- | ----------------------------- | --------------------------- |
| Safety                     | Monthly                       | 2 months                    |
| Schools                    | Daily (imported monthly)      | 2 months                    |
| Rent                       | Monthly                       | 2 months                    |
| Commute                    | Recomputed monthly (ADR02)    | 2 months                    |
| Groceries and amenities    | Monthly (Overture)            | 2 months                    |
| Parks                      | Monthly (Overture)            | 2 months                    |
| Postcode lookup            | Quarterly                     | 6 months                    |
| Air quality                | Every few years               | Never; show its date only   |

- NFR-4: A new source release MUST be imported within 7 days of publication, measured by comparing the import job log with the source release date.
- NFR-5: Every data point MUST show its "as of" date. Stale data MUST stay visible with a "may be out of date" label.

### Availability

"Down" means an area report request fails or takes longer than 3 s, checked by an uptime monitor every 5 minutes.

| Mode            | Uptime target              | Allowed downtime           |
| --------------- | -------------------------- | -------------------------- |
| L1 (free tier)  | 99% per month              | About 7 hours a month      |
| L3 (campaign)   | 99.9% during the campaign  | About 43 minutes a month   |

- NFR-6: Uptime MUST be at least 99% per month on L1 and 99.9% during an L3 campaign, measured by the uptime monitor.
- NFR-7: When a source is down, the app MUST keep serving the last good data with its "as of" date. The import job retries later. No source is called while the user searches.
- Risk: Supabase Free pauses a project after about a week with no activity. A scheduled ping must keep it awake.

### Capacity estimates

#### Users and traffic

Working: 20 requests per user per day. Average requests per second = requests per day / 86,400. Peak = 10 x average.

|                          | Normal    | Spike day (for example, a Reddit post) | L3 target  |
| ------------------------ | --------- | -------------------------------------- | ---------- |
| Daily users              | 10        | 500                                    | 10,000     |
| Requests per day         | 200       | 10,000                                 | 200,000    |
| Average requests/second  | 0.002     | 0.12                                   | 2.3        |
| Peak requests/second     | under 0.1 | about 1                                | about 25   |

- The L3 target is not 100x of the normal day, because that is too small to stress any setup. It is about 20x the spike day.
- Read/write ratio: nearly 100% reads. Users only read. Writes come only from the import jobs.
- NFR-8: The system MUST meet NFR-1 to NFR-3 at 25 requests per second on L3, measured by a k6 load test. The test then raises the load until the system breaks.

#### Data size and source calls

Check: London must fit in the 500 MB limit of Supabase Free. Sizes are rough estimates.

| Data                                                    | Rough size   |
| ------------------------------------------------------- | ------------ |
| Area boundaries (5,000 LSOAs, simplified shapes)        | 10 MB        |
| Postcode lookup (about 300,000 London postcodes)        | 30 MB        |
| Crime, counts per LSOA per month (12 months)            | 40 MB        |
| Commute (5,000 LSOAs x 6 hubs, 12 months)               | 35 MB        |
| Groceries, amenities, parks and schools (points)        | 10 MB        |
| Rent, air quality and other factor values               | under 5 MB   |
| Total, with indexes (about 1.5x)                        | about 200 MB |

- Raw crime records are about 200 MB a year, so only counts per LSOA per month are stored.
- TfL: 30,000 journeys a month. At 500 calls per minute this takes about 1 hour.
- All other sources are bulk file downloads, a few each month.
- NFR-9: The London database MUST stay under 500 MB on L1, measured by the database size report after each import.

## Governance requirements

How the rules work:
- Every data field has tags: category (for example crime or rent), source, licence and attribution text.
- Each jurisdiction has one rules file, for example `uk.yaml`.
- The property's jurisdiction decides what is shown and how. The user's location decides how their personal data is handled.
- UK rules are written now. US rules come when work on DFW starts.

Rules:
- GOV-1: Every response MUST pass the rules check in one place on the server before it is sent. A test MUST fail the build if a response breaks a rule.
- GOV-2: A field MUST be shown only if a rule for the property's jurisdiction explicitly allows it.
- GOV-3: Fail closed. A jurisdiction with no rules file, or with a missing rule, MUST get the strictest rule set.
- GOV-4: Three synthetic jurisdictions MUST be tested:
  - `test-minimal`: very few rules. Proves that allowed fields come through.
  - `test-strict`: bans most categories. Proves that banned fields are removed.
  - `test-missing`: no rules file. Proves that it behaves exactly like `test-strict`.

### What data can be shown

Allowed in the UK (MVP): the 7 MVP factors and the postcode lookup.
- Safety: crime counts per area, by crime type. No single crime events.
- Schools: phase and location.
- Rent: borough average.
- Air quality, commute, groceries and amenities, parks.

Rules:
- GOV-5: Only the categories listed above MAY be shown for a UK property.
- GOV-6: Crime MUST be shown as counts per area by crime type, never as single crime events.
- GOV-7: These MUST NOT be shown in any jurisdiction, even if a rules file allows them:
  - Demographic data: ethnicity, religion, nationality, age mix, income and similar.
  - Any score or ranking of areas, including scores about politics or religion.
  - Prices from scraped or unlicensed sources.
- GOV-8: Places of worship MUST NOT be a filter. They MAY appear only as a neutral place on the map, with no count and no score.

### How data is shown

- GOV-9: Every value MUST be a raw figure with its unit and area level, for example "Borough average, 2-bed: £2,150".
- GOV-10: Every value MUST show its source and "as of" date (NFR-5). A missing value MUST show "[Factor] data not available" (ADR04).
- GOV-11: These notes MUST be shown next to their factor:

| Factor      | Note                                                               |
| ----------- | ------------------------------------------------------------------ |
| Safety      | "Police figures are an indication only, not official statistics."  |
| Air quality | "Modelled, not measured."                                          |
| Commute     | "Approximate: from the area centre, weekday morning peak."         |
| Rent        | "Borough average. See listings for actual rents."                  |

- GOV-12: Every page MUST show "This is information only, not legal or financial advice."

### Data licence terms

All MVP sources allow storage and commercial use.

| Source                              | Licence                              | Attribution to show                                                                                  |
| ----------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Police, schools, rent, air quality  | OGL v3.0                             | "Contains public sector information licensed under the Open Government Licence v3.0."                |
| Postcode lookup                     | OGL v3.0                             | OS, Royal Mail and ONS lines (Spike findings)                                                        |
| TfL commute                         | TfL licence (based on OGL v2.0)      | "Powered by TfL Open Data", plus OS and Geomni lines (Spike findings)                               |
| Overture (amenities, parks)         | CDLA Permissive 2.0 / Apache 2.0     | "© Overture Maps Foundation" (to confirm)                                                            |

- GOV-13: All attribution lines MUST appear on an "About the data" page. The lines for the data on a page MUST also appear in that page's footer.
- GOV-14: A field whose licence is unknown MUST NOT be shown (fail closed).
- GOV-15: TfL terms MUST be checked before each monthly commute recompute. If the licence ends, the stored travel times MUST no longer be used.

### Personal data handling

The MVP collects very little: there are no accounts and no "notify me" email.

| What we collect                         | Why                            | How long we keep it            |
| --------------------------------------- | ------------------------------ | ------------------------------ |
| IP address in server logs               | Security and debugging         | 30 days, then deleted          |
| Page views, through cookieless analytics | To see if anyone uses the app  | Totals only, no personal data  |

- GOV-16: The app MUST NOT set cookies, so no cookie banner is needed.
- GOV-17: UK GDPR MUST apply to all users, wherever they are. It is the stricter law, and this follows the fail closed rule.
- GOV-18: Server logs with IP addresses MUST be deleted after 30 days.
- GOV-19: A privacy notice page MUST list what is collected and give a contact email.
- GOV-20: Search filters and postcodes MUST NOT be linked to a person.

## Open questions

<!--
Things you have not decided yet. For each: the question, the options, and who or what will decide it (an ADR, a spike, more data). Moving items out of this list is progress.
-->
