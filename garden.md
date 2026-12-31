# febov

febov is a Python utility that inspects TOML files for superkey fix issues and returns a precise exit code.

febov - superkey fix for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: arrays of tables ([[x]]) and plain arrays look similar but behave differently, while dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m febov sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys.

## Sample output

```
febov [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
febov [note] table #2: dotted keys and table headers can define the same table in c
febov [pass] table #3: local date-times carry no offset and are easy to misread as 
febov [pass] table #4: integers are 64-bit, so larger values must be strings
febov [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
febov [repair] table #6: a table cannot be defined twice, even with the same keys
febov [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
febov [pass] table #8: dotted keys and table headers can define the same table in c
febov [note] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

febov only handles superkey fix for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
