# nosuz

nosuz is a Python utility that inspects TOML files for arrhdr count issues and returns a precise exit code.

nosuz - arrhdr count for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m nosuz sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
nosuz [repair] table #1: local date-times carry no offset and are easy to misread as 
nosuz [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
nosuz [note] table #3: dotted keys and table headers can define the same table in c
nosuz [note] table #4: a table cannot be defined twice, even with the same keys
nosuz [repair] table #5: integers are 64-bit, so larger values must be strings
nosuz [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
nosuz [note] table #7: local date-times carry no offset and are easy to misread as 
nosuz [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
nosuz [pass] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

nosuz only handles arrhdr count for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
