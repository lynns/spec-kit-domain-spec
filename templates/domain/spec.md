# [Domain name] Domain Spec

**As of**: [YYYY-MM-DD], commit [sha] on `main` · **Features folded in**: [history.md](history.md)

## Overview

[What this domain manages, and who uses it where, in 2–4 sentences.]

## Terms

| Term | Meaning |
|---|---|
| [term] | [meaning] |

## Rules

Only rules that are true now. Each rule carries the tag of the feature that set
or last changed it, for example `(012-loan-renewal)`. A rule that no spec states
is taken from the code and marked `(from code)`, for example
`(from code, 012-loan-renewal)`; it describes the code and binds nobody until a
spec states it.

### [Rule group]

- **R-001**: [rule] ([feature tag])

## Edge Cases

- [boundary situation and expected behaviour] ([feature tag])

## Decisions

Decisions whose reason is not obvious from the rules alone.

| Decision | Reason | Source |
|---|---|---|
| [decision] | [reason] | [feature Clarifications / incident / code comment] |

## Related Domains

| Domain | Relationship |
|---|---|
| [link to domain] | [what this domain provides to or takes from it] |

## Needs Confirmation

Open questions about intent. Rows written at the initial consolidation record
places where an older spec or document disagreed with the existing code; for
those rows only, the rules above follow the code until a feature spec decides
them. After that, a disagreement between a spec and the code is never recorded
here: it blocks the update until the code is fixed or the spec is amended.

| # | What | Spec / document | Code |
|---|---|---|---|
| 1 | [difference] | [path and item] | [path] |
