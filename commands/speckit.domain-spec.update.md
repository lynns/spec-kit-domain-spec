---
description: "Fold the implemented feature into the canonical domain specs, with the spec as the source of truth"
---

# Domain Spec Update

After a feature is implemented, update the canonical domain specs under
`<domains_dir>/` so they state the rules the feature's spec set. **The spec is
the source of truth.** This command first checks that the code conforms to the
spec, and writes nothing while the two disagree. This command runs as a
mandatory `after_implement` hook. Run it manually too after a change that did
not go through `/speckit-implement` but changed behaviour, such as a bug fix
(pass the feature directory or an `extra_change_dirs` directory as
`$ARGUMENTS`). A description alone is not enough: see
[Change Record Required](#change-record-required).

## Hook Dispatch Contract

`/speckit-implement` reads this mandatory `after_implement` hook from
`.specify/extensions.yml` and runs `speckit.domain-spec.update` under the
invocation name your agent uses. Emit the dispatch line in the form the core
command asks for, for example:

```text
EXECUTE_COMMAND: speckit.domain-spec.update
```

If other `after_implement` hooks are registered (code review, auto-commit),
this one should run after review and before commit so the commit includes the
domain spec changes.

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Configuration

Read `.specify/extensions/domain-spec/domain-spec-config.yml`, then apply
`.specify/extensions/domain-spec/local-config.yml` on top if it exists. For any
missing key use the default documented in
`.specify/extensions/domain-spec/config-template.yml`. Below, `<domains_dir>`,
`<language>`, `labels.*` and the other names refer to these values.

If `<domains_dir>/index.md` does not exist, say so, suggest
`speckit.domain-spec.bootstrap`, and pass without edits.

## Feature Context Resolution

Resolve `FEATURE_DIR` from `.specify/feature.json` (`feature_directory`) first,
then from `.specify/scripts/bash/check-prerequisites.sh --json --paths-only`
(or `.specify/scripts/powershell/check-prerequisites.ps1 -Json -PathsOnly`).
If `$ARGUMENTS` names a directory matching `feature_dirs` or `extra_change_dirs`,
use that instead.

## Change Record Required

The spec can only win if it was written down. This command needs a **change
record**: a document that states the intended behaviour of the change.

- For a feature, the change record is `<FEATURE_DIR>/spec.md` together with
  `<FEATURE_DIR>/data-model.md` and `<FEATURE_DIR>/contracts/*` if present.
- For an `extra_change_dirs` directory, the change record is whatever documents
  it holds (assessment, fix notes), provided they state what the behaviour
  should be after the change, not only what was wrong.

Stop without edits, as an Important issue, when:

- `$ARGUMENTS` gives only a description and no directory resolves to a change
  record for this change; or
- the resolved directory holds no document that states the intended behaviour
  the diff changes.

Tell the user to write the intended behaviour first (for example with
`/speckit-specify`, or in the project's bug-fix change directory) and re-run.
Do not write a change record yourself from the diff, and do not fall back to
describing the code.

## Inputs

- `<domains_dir>/index.md` — authoring rules and file-name constraints. Follow
  them exactly.
- The change record. In `<FEATURE_DIR>/spec.md`, read especially
  `## <labels.affected_domains>`, Functional Requirements, acceptance
  scenarios, edge cases and Clarifications. Read `<FEATURE_DIR>/data-model.md`
  and `<FEATURE_DIR>/contracts/*` if present.
- The current domain specs of every domain the change may touch: `spec.md`,
  `data-model.md` and `contracts/*`.
- The implementation diff: merge-base with `origin/<base_branch>` (or
  `<base_branch>`) to `HEAD`, plus uncommitted changes. Without git, ask the
  user which files changed.
- Changes in the diff to any `data_sources` path: new, renamed or removed
  fields, keys, columns or tables, and changed meaning or value sets.

The diff is evidence. Use it to find the domains the change touched, to check
whether the code conforms to the spec, and to fill in what no spec states. It
never overrides a spec.

## Conformance Check

Do this before editing any file.

### Order of authority

1. **The change record** decides everything it states about this change.
2. **Existing domain rules that are not marked `<labels.from_code>`** decide
   everything the change record does not change. They were set by earlier
   specs and still bind.
3. **The code** decides only what neither of the above states.

### Classify

Go through every requirement of the change record that falls in a touched
domain, and every behaviour change in the diff. Put each one in exactly one
class:

- **Conforming** — the code does what the change record states. This becomes a
  rule tagged with the change (rule 4).
- **Unspecified** — the code does something (a field, an endpoint shape, an
  edge case, a default) that neither the change record nor an unmarked domain
  rule states, and that contradicts neither. This is recorded from the code and
  marked `<labels.from_code>` (rule 5).
- **Blocking mismatch** — any of:
  - the code contradicts something the change record states;
  - the change record states a requirement the code does not implement, in
    whole or in part;
  - the diff changes behaviour that an existing unmarked domain rule states,
    and the change record does not change that rule.

If you cannot tell whether a difference is a contradiction or only silence,
for example because the change record is ambiguous, treat it as a blocking
mismatch and say what is ambiguous. Do not resolve the ambiguity in the code's
favour.

Search before you classify (rule 11). A requirement is "not implemented" only
after an exhaustive search of the code, not because the diff lacks an obvious
hunk for it.

### On any blocking mismatch

Edit no file: no domain spec, no `history.md`, no `index.md`. This holds even
for domains whose own changes all conform; the update is all or nothing.

Report every blocking mismatch as an Important issue and stop. For each, give:

- the change-record item (for example `FR-006`) or the domain rule ID (for
  example `loan` R-004) that the spec side comes from;
- the code location;
- what the spec states and what the code does.

Then tell the user the two ways forward, and let the user choose:

- **Fix the code** so it conforms, for example by running `/speckit-converge`
  and `/speckit-implement` again, then re-run this command.
- **Amend the change record**, if implementation showed that the spec was
  wrong. That is a decision about intent and it is the user's. After the user
  has changed the change record, re-run this command.

Never do any of the following to get past a mismatch:

- record the code's behaviour "for now";
- edit the change record or a feature directory yourself;
- reclassify a contradiction as Unspecified;
- add a `## <labels.needs_confirmation>` row in place of stopping.

## Rules

These apply once the conformance check has found no blocking mismatch.

1. **The spec is the source of truth.** Write the rules the change record
   states. Never write a rule the code contradicts or does not implement, and
   never write the code's behaviour over a spec's.
2. **Edit only domains the change actually touched.** Start from
   `## <labels.affected_domains>`, then add any domain whose code, data source,
   endpoint, CLI flag or screen appears in the diff. Drop any listed domain
   that neither the change record's requirements nor the diff touched. In a
   domain whose rules did not change, you may still correct a related-domains
   row that the change made stale (for example a new caller of a shared rule);
   do not add a `history.md` row for that.
3. **Write only what is now true.** Replace superseded rules in place. Do not
   keep "previously X" in `spec.md`, `data-model.md` or `contracts/`. The old
   rule goes into the `## <labels.retired_rules>` table of `history.md` with the
   feature that replaced it.
4. **Tag every changed or new rule** with its origin. With
   `rule_tag: feature_dir` use the feature directory name, for example
   `(012-loan-renewal)`. With `rule_tag: issue_key` use the key matching
   `issue_key_pattern` from the directory name or spec, for example `(LIB-412)`.
5. **Mark what no spec states.** Tag an Unspecified item with
   `<labels.from_code>` followed by the tag from rule 4, for example
   `(from code, 012-loan-renewal)`. In a table (`data-model.md`, `contracts/`),
   put the marker in the meaning or definition cell. A marked rule describes
   the code and binds nobody:
   - a later diff may change it without a mismatch; update the rule and keep
     the marker;
   - when a later change record states it, replace the marker with that
     change's plain tag. Add a `## <labels.retired_rules>` row only if the rule
     itself changed.
6. **Add one row to `history.md`** of each touched domain: the tag from rule 4,
   a link to the feature's `spec.md` (or the change directory), and one line on
   what changed in that domain.
7. **Shared rules live in one place.** For each `common_domains` entry, rules
   described by `entry.owns` are written only in `<domains_dir>/<entry.path>/`.
   Other domains link to it and do not restate it.
8. **Resolve rows the change settled.** If the change record decides a recorded
   `labels.needs_confirmation` row and the code conforms, delete the row and
   record the decision in `history.md`. Do not add a row for a disagreement
   between the spec and the code; that is a blocking mismatch. Add a row only
   for an open question about intent that is not a disagreement, for example a
   marked rule that looks like a bug.
9. **Never invent a reason.** In `## <labels.decisions>`, give a reason only if
   the change record, its Clarifications or a code comment states one.
10. **Do not touch** feature directories (`feature_dirs`), `extra_change_dirs`,
    `README.md`, agent instruction files (`AGENTS.md`, `CLAUDE.md`,
    `.github/copilot-instructions.md`, `.cursor/rules/`, and the like),
    `secondary_docs` or any `protected_paths` entry.
11. **Search exhaustively before claiming absence.** Before saying something has
    no caller, reader or writer, or that a requirement is not implemented,
    search `source_dirs` (or the whole repository) across all file types. With
    `search_tool: auto`, use graft if it is available, else `rg`, else
    `grep -rna` (plain `grep -r` silently skips files it thinks are binary).
12. **Do not write a partial canonical spec.** If a touched domain still has
    status `labels.status_planned` in `index.md`, add the feature to that
    domain's row in `index.md` and report that the domain still needs
    consolidation (`speckit.domain-spec.bootstrap <domain>`).
13. **Write prose in `<language>`.** Keep paths, identifiers, field names, flags,
    environment variables, issue keys and error codes verbatim.

## Output

- Edit the domain spec files in place.
- Update `<domains_dir>/index.md` if a domain's source-feature list changed.
- Report in `<language>`: the domains changed, the rules added/changed/retired
  with their IDs, the rules marked `<labels.from_code>` (added, changed, or
  promoted to a plain tag), the `labels.needs_confirmation` rows added or
  resolved, and any domain you expected to change but did not (with why).

## Gate Policy

- If there is no change record, report it as an Important issue and stop
  without edits ([Change Record Required](#change-record-required)).
- If the conformance check finds a blocking mismatch, report every mismatch as
  an Important issue and stop without edits
  ([Conformance Check](#conformance-check)).
- If the change touches a `labels.status_consolidated` domain and that domain's
  spec was not updated, report it as an Important issue and stop before
  completion.
- If no domain behaviour changed (for example a pure refactor or test-only
  change), say so and pass without edits.
