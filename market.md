# towap

I wrote towap after the third time stapling score in TLS certificates broke a release; it is one Python file.

towap - stapling score for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m towap sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
towap [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
towap [pass] certificate #2: wildcards cover exactly one label, not sub-subdomains
towap [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
towap [repair] certificate #4: clock skew on a client makes a fresh certificate look not-ye
towap [pass] certificate #5: intermediate certificates must be sent by the server; client
towap [repair] certificate #6: public certificate lifetimes are capped and keep getting sho
towap [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
towap [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
