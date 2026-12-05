# rezad

rezad validates locale identifiers for grandfathered fix and reports problems in a stable, sortable format.

Grandfathered fix checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about grandfathered fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/rezad/releases) and [wiki](https://github.com/tahuq/rezad/wiki)

## The problem

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/tahuq/rezad
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m rezad sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--json` | emit a JSON array of findings |

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales.

## Example run

```
[WARN] rezad locale=1 plural rules vary: some languages have six plural forms
[OK] rezad locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] rezad locale=3 fallback chains decide what a user sees when a translation i
[OK] rezad locale=4 sorting order depends on locale, not on code point order
[WARN] rezad locale=5 script subtags like zh-Hant matter more than region for Chin
[OK] rezad locale=6 number formatting swaps comma and period between locales
[OK] rezad locale=7 plural rules vary: some languages have six plural forms
[FIXABLE] rezad locale=8 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
