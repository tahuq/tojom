# tojom

tojom validates locale identifiers for rtl detect and reports problems in a stable, sortable format.

Rtl detect checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/tojom/releases)
- [Wiki](https://github.com/tahuq/tojom/wiki)

## The problem

Edge cases drive this project. Example one: script subtags like zh-Hant matter more than region for Chinese. Example two: number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/tahuq/tojom
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tojom sample.locale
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## Checks

- Plural rules vary: some languages have six plural forms.
- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[FIXABLE] tojom locale=1 script subtags like zh-Hant matter more than region for Chin
[WARN] tojom locale=2 number formatting swaps comma and period between locales
[WARN] tojom locale=3 plural rules vary: some languages have six plural forms
[WARN] tojom locale=4 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
