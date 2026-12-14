# ADR08: Property and User Jurisdiction Rules

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

The app covers London first and Dallas-Fort Worth later, so two sets of laws apply. Rules on what data can be shown (for example US Fair Housing) depend on where the property is. Rules on personal data (for example UK GDPR, Texas TDPSA) depend on where the user is. A user in the US can research a property in London, so the two can differ in one request.

In the MVP the app collects very little personal data: IP addresses in server logs and cookieless page view totals. There are no accounts and no "notify me" email.

## Decision

Two jurisdictions apply to each request:
- **The property's jurisdiction decides what data is shown and how** (GOV-2, GOV-5 to GOV-15). Each jurisdiction has one rules file, for example `uk.yaml`.
- **The user's location decides how their personal data is handled.** For the MVP, UK GDPR applies to all users wherever they are (GOV-17).

Reasons:
- Display rules belong to the place where the property is, so a London report looks the same for every user.
- UK GDPR is the stricter of the laws in scope, so applying it to everyone meets all of them and follows the fail closed rule (ADR09).
- The MVP needs no code to detect the user's location.

## Alternatives Considered

### Detect the user's location and apply that law

- Pros: each user gets exactly the rules of their own law.
- Cons: needs location detection from the IP address, which is not always correct, and a rule set per law, for very little personal data.
- Rejected because: one strict law for everyone is simpler and still meets all laws in scope.

## Consequences

- Each response needs the property's jurisdiction before the rules check runs (GOV-1).
- Personal data handling has one rule set to build and test.
- If the app later collects more personal data (for example "notify me"), revisit whether one law for all users is still enough.
- US display rules (including Fair Housing) are written when work on DFW starts.
