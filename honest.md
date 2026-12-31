# kubut

I wrote kubut after the third time deletechr guard in TOML files broke a release; it is one Python file.

kubut - deletechr guard for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m kubut sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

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
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
kubut [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
kubut [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
kubut [note] table #3: integers are 64-bit, so larger values must be strings
kubut [note] table #4: a table cannot be defined twice, even with the same keys
kubut [note] table #5: dotted keys and table headers can define the same table in c
kubut [pass] table #6: local date-times carry no offset and are easy to misread as 
kubut [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
kubut [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
kubut [note] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kubut only handles deletechr guard for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
