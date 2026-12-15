# ADR09: Fail Closed Governance Rules

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

Each jurisdiction has a rules file that says which data fields can be shown and how (ADR08). A rules file can be missing, for example for a new city, or a rule can be missing, for example for a new field. The app must not show data it has no right to show, such as banned categories or data with an unknown licence.

## Decision

Fail closed:
- A field is shown only if a rule for the property's jurisdiction explicitly allows it (GOV-2).
- A jurisdiction with no rules file, or with a missing rule, gets the strictest rule set (GOV-3).
- A field with an unknown licence is not shown (GOV-14).

Three synthetic jurisdictions test this (GOV-4):
- `test-minimal`: very few rules. Proves that allowed fields come through.
- `test-strict`: bans most categories. Proves that banned fields are removed.
- `test-missing`: no rules file. Proves that it behaves exactly like `test-strict`.

Reasons:
- A missing rule then hides data instead of leaking it. A gap is visible and safe to fix.
- It matches the vision principle "Fail closed".

### Flow

The check runs for each field before a response is sent.

```mermaid
flowchart TD
    F[Field in response] --> R{Rules file for the property's jurisdiction?}
    R -->|No| S[Use the strictest rule set]
    R -->|Yes| A{Rule explicitly allows this field?}
    S --> A
    A -->|No| H[Hide the field]
    A -->|Yes| L{Licence known?}
    L -->|No| H
    L -->|Yes| V[Show the field]
```

## Alternatives Considered

No other options were considered. The vision already sets fail closed as a principle.

## Consequences

- Every new field or jurisdiction needs a rule before its data appears. Forgetting a rule hides data, so the tests must make such gaps easy to spot.
- The rules check runs in one place on the server before any response is sent, and a test fails the build if a response breaks a rule (GOV-1).
