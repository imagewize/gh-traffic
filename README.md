# gh-traffic

A [GitHub CLI](https://cli.github.com/) extension that shows repository traffic — views, clones and top referrers — as formatted tables, for one repo or several at once.

GitHub only keeps 14 days of traffic data and only shows it to people with push access, so this is a quick way to read it from the terminal and compare repos side by side.

## Install

```bash
gh extension install imagewize/gh-traffic
```

Needs [`gh`](https://cli.github.com/) (authenticated) and [`jq`](https://jqlang.github.io/jq/).

## Usage

```bash
gh traffic imagewize/nynaeve                       # views (default)
gh traffic --all imagewize/nynaeve imagewize/wp-ops
gh traffic --views --clones --days 7 imagewize/nynaeve
gh traffic --clones imagewize/nynaeve              # clones only
gh traffic --all --summary imagewize/nynaeve imagewize/wp-ops imagewize/aludra
gh traffic --all --json imagewize/nynaeve          # machine-readable
gh traffic --help

# Your 25 most recently pushed public repos, across accounts
gh traffic --views --clones --summary --owner jasperf --owner imagewize
gh traffic -s -n 10 -o imagewize                 # top 10 instead
```

| Flag | Effect |
|------|--------|
| `-v`, `--views` | Include page views (the default when no section flag is given) |
| `-c`, `--clones` | Include clone counts; on its own, clones only |
| `-r`, `--referrers` | Include top referring sites |
| `-a`, `--all` | Views, clones and referrers |
| `-d`, `--days N` | Limit day-series sections to the last N days (max 14) |
| `-s`, `--summary` | Only the cross-repo rollup table |
| `--sort-by COL` | Sort the summary by `unique-views` or `unique-clones` |
| `-o`, `--owner OWNER` | Add OWNER's public repos you can push to (repeatable) |
| `-n`, `--limit N` | With `--owner`, keep the N most recently pushed (default 25) |
| `-j`, `--json` | Raw JSON instead of tables |
| `-q`, `--quiet` | Suppress header rows |
| `-V`, `--version` | Show the version |

Section flags name exactly what is shown: `--clones` alone shows clones only, `--views --clones` shows both, and `--all` adds referrers.

`--owner` skips private repos, forks, archived repos and repos you can't push to (the traffic API would refuse them). Repos from all owners are pooled, sorted by last push and cut to `--limit`; repos you also name as arguments are always kept. When `--limit` leaves repos out, a notice on stderr says how many are shown and which limit shows them all.

With more than one repo, a summary table (one row per repo, 14-day totals) is printed first.

## Reading the numbers

Views count page loads by humans. Clones count `git clone`, which is dominated by CI runners, mirrors and package resolvers rather than people. A repo with 3 unique viewers and 200 unique cloners is being fetched by automation, not read.

For longer-term tracking, run it on a schedule and append the `--json` output to a file — GitHub will not give you more than two weeks back.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## History

This started as `scripts/git/gh-traffic.sh` in [imagewize/wp-ops](https://github.com/imagewize/wp-ops) and moved here because it has nothing to do with WordPress.

## License

MIT. See [LICENSE.md](LICENSE.md).
