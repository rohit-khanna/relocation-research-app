# Requirements

See `vision.md` for intent and scope.

<!--
HOW TO USE THIS DOC
- Requirements say WHAT the system must do and HOW WELL. Not HOW it is built.
  "Report loads in under 1 s" is a requirement. "Use Redis" is a design decision (goes in an ADR).
- Every requirement should be testable. If you cannot write a test or a measurement
  for it, rewrite it.
- Give each requirement an ID (e.g. UC-1, NFR-3, GOV-2). Design docs, ADRs, OpenSpec
  specs and tests can then point back to it.
- Use MUST / SHOULD / MAY to show priority.
- Write numbers, not adjectives. "Fast", "reliable", "scalable" are not requirements.
- Delete these comments once a section is filled in.
-->

## Personas

<!--
Who uses the system. 2-3 personas is enough. For each:
- Name and one-line description (e.g. "Priya, software engineer on H-1B, moving to London with two kids").
- Goal: what they want to get done.
- Context: device, time pressure, what they already know, what they do not know.
- Pain today: what they do now and why it is bad.
Also think about non-human or internal "users": an operator who checks data
pipelines, or a data provider whose licence you must respect.
-->

## Use cases

<!--
What a persona does with the system, step by step. One use case per action.
Format:
  UC-1: <short title>
  Actor: <persona>
  Trigger: <what starts it>
  Main flow: 1. ... 2. ... 3. ...
  Alternate / error flows: <data missing, source down, unknown postcode, ...>
  Result: <what the user sees at the end>
Tips:
- Start with the 3-5 most important ones. More can come later.
- Error flows matter most for system design: they drive caching, fallbacks and
  "not available" handling.
- Mark which use cases are in the MVP and which are later.
-->

## MVP scope

<!--
The smallest version that proves the idea and the design. Be explicit about
what is IN and what is OUT. Out-of-scope lists prevent scope creep.
-->

### Cities

<!--
Which cities, in what order, and what "done" means for each city.
-->

### Factors (6-8)

<!--
Make a table with one row per factor:
  | Factor | What the user sees | Unit of area | Source (UK) | Source (US) | Update frequency | Licence |
Ask for each factor:
- Is there an official/licensed source in BOTH countries? If not, how is "not available" shown?
- At which area level is the data (postcode, LSOA, borough, county)?
- Does it pass the legal rules in vision.md (no demographics, no scoring of religion/politics)?
-->

## Non-functional requirements

<!--
How WELL the system must work. Each one needs a number, a condition and a way to
measure it. Format:
  NFR-1: <metric> MUST be <target> under <condition>, measured by <how>.
Example (generic): "NFR-1: p95 search response time MUST be under 500 ms at
50 requests/second, measured by k6 at the edge."
Tip: give separate targets for L1 (always-on, free tier) and L3 (campaign) where
they differ.
-->

### Latency

<!--
Use percentiles (p50, p95, p99), not averages. Say which request (search, report,
compare) and whether it is a cache hit or miss.
-->

### Data freshness

<!--
How old data may be before it counts as stale, per factor. Crime may update monthly,
school ratings yearly. Say what the user sees when data is stale (e.g. "as of" date).
This becomes your data-freshness SLO.
-->

### Availability

<!--
Target uptime as a percentage over a period (e.g. 99% per month), and what counts as
"down". Also say what must still work when an upstream source is down
(e.g. serve last known data with its date).
-->

### Capacity estimates

<!--
Back-of-envelope numbers. Show your working so a reviewer can check it.
- Users: daily active users, peak requests per second (and the x100 design target).
- Read/write ratio.
- Data volume: number of areas x factors x history, size per row, total GB per city.
  Check this against the 500 MB Supabase Free limit.
- Upstream calls: requests per day to each source, against their rate limits.
These numbers set the load targets for the L3 evidence campaign.
-->

## Governance requirements

<!--
The core of this project. Write each rule as a testable statement with an ID.
Example format: "GOV-1: A response for a US property MUST NOT contain any field
tagged 'demographic'."
Remember the two jurisdictions: the PROPERTY decides display; the USER decides
personal-data handling. And fail closed when rules are missing.
Include the synthetic test jurisdictions (test-minimal, test-strict, test-missing)
and what each must prove.
-->

### What data can be shown

<!--
Which data categories are allowed or banned, per jurisdiction.
-->

### How data is shown

<!--
Display rules: required disclaimers, raw figures vs scores, rounding, source and
date labels, "not available" wording.
-->

### Data licence terms

<!--
For each source: licence name, required attribution text, commercial use allowed or
not, caching/storage limits. A field whose licence is unknown should not be shown
(fail closed).
-->

### Personal data handling

<!--
What personal data you collect (e.g. email for "notify me", analytics, IP in logs),
why, how long you keep it, and the user's rights (access, delete). Which law applies
depends on the USER's location (e.g. UK GDPR, Texas TDPSA).
-->

## Open questions

<!--
Things you have not decided yet. For each: the question, the options, and who or
what will decide it (an ADR, a spike, more data). Moving items out of this list is
progress.
-->
