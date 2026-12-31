# qudiv

I wrote qudiv after the third time spec score in TOML files broke a release; it is one Python file.

qudiv - spec score for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qudiv sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
qudiv [note] table #1: a table cannot be defined twice, even with the same keys
qudiv [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
qudiv [repair] table #3: local date-times carry no offset and are easy to misread as 
qudiv [note] table #4: dotted keys and table headers can define the same table in c
qudiv [note] table #5: integers are 64-bit, so larger values must be strings
qudiv [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
qudiv [note] table #7: a table cannot be defined twice, even with the same keys
qudiv [note] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qudiv only handles spec score for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
