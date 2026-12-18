# malog

malog validates INI and config files for unicode keys and reports problems in a stable, sortable format.

Unicode keys checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/malog
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m malog sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## The problem

There is no INI standard; every parser picks its own comment and escape rules. That alone justifies a check. Add the fact that repeated keys either override, append or raise, depending on the library.

## Checks

- Section names may or may not be case-sensitive.
- Keys outside any section are accepted by some parsers and rejected by others.
- Inline comments after a value are part of the value for some parsers.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[FIXABLE] malog setting=1 there is no INI standard; every parser picks its own comment
[FIXABLE] malog setting=2 repeated keys either override, append or raise, depending on
[OK] malog setting=3 section names may or may not be case-sensitive
[OK] malog setting=4 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
