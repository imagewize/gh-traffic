# Changelog

All notable changes to this project are documented here. Versions follow [Semantic Versioning](https://semver.org/).

## [1.3.0] - 2026-12-26

### Added

- **A notice when `--limit` leaves repos out**, such as `Showing 25 of 40 repos (--limit 25 keeps the most recently pushed); use --limit 40 to see all`. Before, a repo with traffic but no recent push was dropped silently. It goes to stderr, so piped tables and `--json` output are unchanged.

## [1.2.0] - 2026-12-16

### Added

- **`-o`, `--owner OWNER`** (repeatable) finds repos instead of making you name them: an account's public, non-fork, non-archived repos that you can push to. One GraphQL call per owner.
- **`-n`, `--limit N`** keeps the N most recently pushed of those, pooled across owners (default 25). `gh traffic -s -v -c -o jasperf -o imagewize` gives a rollup of your 25 most recently active public repos.

## [1.1.0] - 2026-12-15

### Added

- **`-v`, `--views`** to ask for views alongside another section: `gh traffic --views --clones` shows views and clones without referrers, which no flag combination could do before (`--all` adds referrers, and only `--summary` drops them again).
- **`-V`, `--version`** prints the version.
- This changelog.

### Fixed

- **The `--clones` help text said it shows clone counts "alongside views".** It doesn't: on its own, `--clones` deliberately shows clones only, so following the help dropped the views columns. For example, `--clones --summary` printed a clones-only summary. The help, the "Views and clones" example and the README now say that each section flag names exactly what is shown. Invocations without `--views` behave as before.

## [1.0.0] - 2026-10-16

### Added

- First release as a GitHub CLI extension (`gh extension install imagewize/gh-traffic`), moved from `scripts/git/gh-traffic.sh` in [imagewize/wp-ops](https://github.com/imagewize/wp-ops) with the same arguments and flags: views, clones and referrers, `--days`, `--summary`, `--sort-by`, `--json` and `--quiet`.

[1.3.0]: https://github.com/imagewize/gh-traffic/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/imagewize/gh-traffic/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/imagewize/gh-traffic/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/imagewize/gh-traffic/releases/tag/v1.0.0
