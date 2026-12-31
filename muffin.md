# marik

I wrote marik after the third time keyname scan in TOML files broke a release; it is one Python file.

marik - keyname scan for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m marik sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
marik [note] table #1: a table cannot be defined twice, even with the same keys
marik [pass] table #2: local date-times carry no offset and are easy to misread as 
marik [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
marik [pass] table #4: integers are 64-bit, so larger values must be strings
marik [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
marik [note] table #6: dotted keys and table headers can define the same table in c
marik [repair] table #7: a table cannot be defined twice, even with the same keys
marik [pass] table #8: local date-times carry no offset and are easy to misread as 
marik [repair] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

marik only handles keyname scan for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
