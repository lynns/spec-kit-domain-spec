# Changelog

All notable changes to this extension are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-17

This fork makes the spec the source of truth. Upstream 0.1.0 wrote the code's
behaviour into the domain specs when the code and the feature spec disagreed.

### Changed

- `speckit.domain-spec.update` runs a conformance check before editing. If the
  code contradicts the feature spec, leaves a stated requirement
  unimplemented, or changes an existing domain rule the feature spec does not
  change, it reports each mismatch as an Important issue and writes nothing.
- `speckit.domain-spec.update` requires a written change record (a feature
  directory or an `extra_change_dirs` directory that states the intended
  behaviour). It no longer accepts a description alone.
- Behaviour that no spec states is still recorded from the code, but marked
  `(from code)`. A marked rule binds nobody until a spec states it.
- "Needs Confirmation" no longer receives spec/code disagreements after the
  initial consolidation; those block the update instead.
- `speckit.domain-spec.context` reports marked rules the feature touches and
  tells the feature spec to state every domain rule it changes.
- Authoring rules in the `index.md` template now put the spec first.

### Added

- `labels.from_code` configuration key (default `from code`).

### Unchanged

- `speckit.domain-spec.bootstrap` still takes its baseline from the existing
  code, once. It now marks rules that no feature spec states as `(from code)`.

### Upgrading from 0.1.0

- Existing domain specs keep working. Untagged rules are treated as decided
  rules; add `(from code)` by hand to any you consider undecided.
- The authoring rules in an already-scaffolded `<domains_dir>/index.md` are not
  rewritten. Copy the "Authoring Rules" section from `templates/index.md`.

## [0.1.0] - 2026-10-28

### Added

- `speckit.domain-spec.context`: loads the domain specs a feature touches
  before `/speckit-specify` and `/speckit-plan` (mandatory hooks).
- `speckit.domain-spec.update`: folds the implementation diff into the touched
  domain specs after `/speckit-implement` (mandatory hook), with a gate when a
  consolidated domain changed but its spec did not.
- `speckit.domain-spec.bootstrap`: scaffolds `specs/_domains/`, proposes a
  domain map from existing feature specs, and consolidates approved domains.
- Templates for `index.md` and per-domain `spec.md`, `data-model.md` and
  `history.md`.
- Configuration for language, directory layout, rule tags, shared-rule domains,
  data sources, protected paths, search tool and section labels.
