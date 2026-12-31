# xusoz

I wrote xusoz after the third time csr map in TLS certificates broke a release; it is one Python file.

xusoz - csr map for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m xusoz sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.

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
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
xusoz [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
xusoz [repair] certificate #2: the subject CN is ignored by modern clients when a SAN exten
xusoz [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
xusoz [note] certificate #4: intermediate certificates must be sent by the server; client
xusoz [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
xusoz [pass] certificate #6: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xusoz only handles csr map for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
