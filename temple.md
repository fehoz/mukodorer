# vijaz

vijaz is a Python utility that inspects TLS certificates for lifetime lint issues and returns a precise exit code.

vijaz - lifetime lint for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: the subject CN is ignored by modern clients when a SAN extension is present. Also, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m vijaz sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
vijaz [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
vijaz [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
vijaz [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
vijaz [repair] certificate #4: intermediate certificates must be sent by the server; client
vijaz [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
vijaz [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
vijaz [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vijaz only handles lifetime lint for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
