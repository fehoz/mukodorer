# wefiq

I wrote wefiq after the third time keyname trace in TOML files broke a release; it is one Python file.

wefiq - keyname trace for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m wefiq sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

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
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
wefiq [repair] table #1: a table cannot be defined twice, even with the same keys
wefiq [repair] table #2: dotted keys and table headers can define the same table in c
wefiq [note] table #3: inline tables cannot span multiple lines in TOML 1.0
wefiq [note] table #4: local date-times carry no offset and are easy to misread as 
wefiq [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
wefiq [pass] table #6: integers are 64-bit, so larger values must be strings
wefiq [repair] table #7: a table cannot be defined twice, even with the same keys
wefiq [note] table #8: dotted keys and table headers can define the same table in c
wefiq [pass] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wefiq only handles keyname trace for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
