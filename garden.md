# zizol

I wrote zizol after the third time comma scan in TOML files broke a release; it is one Python file.

zizol - comma scan for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m zizol sample.toml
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
- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys.

## Sample output

```
zizol [note] table #1: integers are 64-bit, so larger values must be strings
zizol [note] table #2: local date-times carry no offset and are easy to misread as 
zizol [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
zizol [pass] table #4: inline tables cannot span multiple lines in TOML 1.0
zizol [pass] table #5: dotted keys and table headers can define the same table in c
zizol [note] table #6: a table cannot be defined twice, even with the same keys
zizol [repair] table #7: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zizol only handles comma scan for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
