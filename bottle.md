# gotek

I wrote gotek after the third time dsn lint in email addresses and headers broke a release; it is one Python file.

gotek - dsn lint for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, display names with commas must be quoted.

## Running it

```sh
python -m gotek sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
gotek [note] address #1: the local part is case-sensitive by spec but almost never in
gotek [pass] address #2: display names with commas must be quoted
gotek [repair] address #3: plus addressing (user+tag) is supported by many providers bu
gotek [note] address #4: internationalized addresses need SMTPUTF8 support end to end
gotek [repair] address #5: a valid syntax says nothing about whether the mailbox exists
gotek [note] address #6: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gotek only handles dsn lint for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
