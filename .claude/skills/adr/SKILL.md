---
name: adr
description: Create and capture Architecture Decision Records (ADRs) as numbered markdown files in docs/architecture/decisions/. Use this skill whenever the user says "create ADR", "capture this decision as an ADR", "record this decision", "write an ADR for this", "document this architecture decision", or invokes /adr, and also when the user asks to supersede, replace or deprecate an earlier ADR. Use it even if the user does not say "ADR" but clearly wants a decision just made in the conversation (a library, database, framework, API design, hosting or data model choice) written down for the record.
---

# ADR

Capture an architecture decision as a short markdown record, so future readers (people and agents) know what was decided and why, and do not re-decide settled questions.

## Where and how to name the file

- Folder: `docs/architecture/decisions/` at the repository root. Create it if it does not exist.
- Filename: `ADR<NN>-<kebab-case-title>.md`, for example `ADR01-use-postgresql-for-storage.md`.
  - `<NN>` is the next number in sequence, padded to 2 digits (`01`, `02` ... `99`). After 99, keep counting without extra padding (`100`, `101`).
  - The title part is a short summary in kebab case, about 3 to 6 words, lowercase, letters, digits and hyphens only.

### Finding the next number

List the existing files and take the highest number plus one. Do not count files by hand or guess, because gaps or deleted files would give a wrong number.

```bash
ls docs/architecture/decisions 2>/dev/null | sed -n 's/^ADR0*\([0-9][0-9]*\)-.*\.md$/\1/p' | sort -n | tail -1
```

If nothing is printed, this is the first ADR: use `01`. Never reuse or renumber an existing ADR.

## Gather the content

Most of the time the decision was discussed earlier in the conversation. Pull the content from there: the problem, the options that were weighed, what was chosen and why.

- If the decision itself is unclear, ask the user one short question before writing.
- Do not invent alternatives, reasons or consequences that were not discussed. If a section has nothing real to say, write a short honest line such as "No other options were considered." An ADR with made-up reasoning is worse than a short one.
- Use the project's real names (libraries, services, folders) as they appear in the code or conversation.
- Always check whether the decision has a flow, such as a request path, a batch job or an import pipeline, that a diagram would make easier for human reviewers. If it does, add a short Mermaid diagram under a `### Flow` heading at the end of the Decision section. If it does not, skip the diagram.

## Status

- `Accepted` when the user says the decision is made (the usual case for "capture this decision").
- `Proposed` when it is still under discussion or waiting for review.
- `Deprecated` or `Superseded by ADR<NN>` are only set on older records (see below).

## Template

Write the file with these sections. Keep the language simple and the record short: most ADRs fit in one screen.

```markdown
# ADR<NN>: <Title in Sentence Case>

- **Status:** Accepted
- **Date:** <YYYY-MM-DD, today's date>
- **Supersedes:** ADR<NN> (only if this replaces an older ADR; otherwise remove this line)

## Context

What problem or need led to this decision. Include the requirements and limits that matter (scale, cost, team skills, deadlines).

## Decision

What we chose, stated plainly in one or two sentences, followed by the main reasons.

## Alternatives Considered

### <Option name>

- Pros: ...
- Cons: ...
- Rejected because: ...

## Consequences

What follows from this decision: benefits, trade-offs we accept, and any follow-up work.
```

## Superseding an older ADR

When the new decision replaces an earlier one:

1. Add the `Supersedes:` line to the new ADR.
2. In the old ADR, change only its Status line to `Superseded by ADR<NN>`. Do not change anything else in it and never delete it: old ADRs keep the history of why things were done.

To deprecate an ADR without a replacement, change its Status line to `Deprecated` and nothing else.

## Finish

Tell the user the path of the new file (and of any old ADR whose status changed). Do not commit unless the user asks.
