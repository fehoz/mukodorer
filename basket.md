# focah

focah is a Python utility that inspects email addresses and headers for rcptto trace issues and returns a precise exit code.

focah - rcptto trace for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m focah sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
focah [pass] address #1: a valid syntax says nothing about whether the mailbox exists
focah [repair] address #2: the local part is case-sensitive by spec but almost never in
focah [pass] address #3: display names with commas must be quoted
focah [pass] address #4: header lines must be folded under 998 characters
focah [repair] address #5: plus addressing (user+tag) is supported by many providers bu
focah [note] address #6: internationalized addresses need SMTPUTF8 support end to end
focah [note] address #7: a valid syntax says nothing about whether the mailbox exists
focah [note] address #8: the local part is case-sensitive by spec but almost never in
focah [pass] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
