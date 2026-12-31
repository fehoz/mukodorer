# fahog

fahog is a Python utility that inspects email addresses and headers for spoof score issues and returns a precise exit code.

fahog - spoof score for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fahog sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
fahog [repair] address #1: header lines must be folded under 998 characters
fahog [note] address #2: plus addressing (user+tag) is supported by many providers bu
fahog [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
fahog [repair] address #4: the local part is case-sensitive by spec but almost never in
fahog [repair] address #5: display names with commas must be quoted
fahog [repair] address #6: a valid syntax says nothing about whether the mailbox exists
fahog [note] address #7: header lines must be folded under 998 characters
fahog [pass] address #8: plus addressing (user+tag) is supported by many providers bu
fahog [repair] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
