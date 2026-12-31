# hapad

I wrote hapad after the third time rua count in email addresses and headers broke a release; it is one Python file.

hapad - rua count for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hapad sample.email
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, a valid syntax says nothing about whether the mailbox exists.

## What it catches

- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
hapad [pass] address #1: plus addressing (user+tag) is supported by many providers bu
hapad [pass] address #2: a valid syntax says nothing about whether the mailbox exists
hapad [pass] address #3: header lines must be folded under 998 characters
hapad [note] address #4: display names with commas must be quoted
hapad [repair] address #5: the local part is case-sensitive by spec but almost never in
hapad [note] address #6: internationalized addresses need SMTPUTF8 support end to end
hapad [note] address #7: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
