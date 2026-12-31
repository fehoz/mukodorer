# giqik

giqik is a Python utility that inspects URLs for userpass guard issues and returns a precise exit code.

giqik - userpass guard for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m giqik sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
giqik [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
giqik [note] URL #2: percent-encoding is case-insensitive in hex digits but many 
giqik [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
giqik [pass] URL #4: internationalized domain names are compared in punycode form
giqik [pass] URL #5: query parameter order is not significant to most servers but
giqik [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
giqik [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
giqik [pass] URL #8: percent-encoding is case-insensitive in hex digits but many 
giqik [pass] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
