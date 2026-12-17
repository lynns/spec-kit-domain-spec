# Domain Spec Index

This directory holds the canonical **current-state** spec of each domain. Look
here for the rules, data model and contracts that hold today.

Feature spec directories (created by `/speckit-specify`) are change history.
Read them to learn why a rule was set, not as the source of the current rule.
When an older feature spec and a domain spec disagree, the domain spec is right.

The spec is the source of truth, not the code. A feature's spec sets the rules
for its change, and they are folded in here only once the code conforms to
them. Code that disagrees with a spec is a defect to fix, or a reason to amend
the spec deliberately; it is never a reason to rewrite the rule to match.

## Domains

Status: `consolidated` = domain spec written, `planned` = only feature specs so far.

| Directory | Scope | Status | Source features |
|---|---|---|---|
| [`example/`](example/spec.md) | [what it covers] | planned | [001-short-name, 004-short-name] |

Until a `planned` domain is consolidated, read its code and source feature
specs oldest first to learn its current rules.

## Domain Directory Layout

| File | Contents |
|---|---|
| `spec.md` | Current rules, edge cases, decisions, related domains, items that need confirmation |
| `data-model.md` | Data the domain owns: tables, files, keys, state transitions (only if it owns data) |
| `contracts/api.md` | HTTP endpoints, parameters, responses, error meanings (only if it has an API) |
| `contracts/cli.md` | Commands, flags, environment variables, exit codes (only if it has a CLI) |
| `contracts/ui.md` | Screen behaviour rules (only if it has screens) |
| `history.md` | Features folded in, one line each, and retired rules |

`_common/` holds rules that several domains share. A domain spec links to a
common rule instead of restating it.

Templates live in [`_templates/`](_templates/).

## Authoring Rules

1. **The spec is the source of truth.** A rule comes from the feature spec (or
   other change record) that set it. The code is evidence of whether that spec
   was implemented, and it fills in only what no spec states.
2. **Write only what is true now.** "Previously X" goes only in `history.md`.
   A rule is true now when a spec states it and the code conforms to it.
3. **Tag every rule with the feature that set it**, for example
   `(003-loan-limits)`. A rule that no spec states is taken from the code and
   marked `(from code)`, followed by the feature whose change introduced it if
   there is one, for example `(from code, 003-loan-limits)`. A marked rule
   describes the code and binds nobody until a spec states it.
4. **When a spec and the code disagree, do not write the code.** Stop, change
   nothing here, and report the mismatch so the code is fixed or the spec is
   amended. Every behaviour change needs a written change record first. The one
   exception is the initial consolidation by `speckit.domain-spec.bootstrap`,
   which takes a baseline from the existing code and records each difference
   under "Needs Confirmation" in `spec.md`, naming the document item and the
   code location.
5. **Leave out**: user story priorities, one-off migration procedures, lists of
   class or function names, results of a particular run, and the contents of
   tasks/research/quickstart files.
6. Keep paths, identifiers, field names, flags, environment variables, issue
   keys and error codes verbatim.

## File Name Constraints

These keep Spec Kit's scripts from mistaking domain specs for feature specs.

- Do not create files named `plan.md`, `tasks.md` or `README.md` under this
  directory.
- Do not name a domain directory like a feature directory (`001-...`, or an
  issue key such as `PROJ-123-...`).
