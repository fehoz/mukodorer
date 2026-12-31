# tadix

tadix is a Python utility that inspects URLs for loopback guard issues and returns a precise exit code.

tadix - loopback guard for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m tadix sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
tadix [repair] URL #1: internationalized domain names are compared in punycode form
tadix [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
tadix [repair] URL #3: query parameter order is not significant to most servers but
tadix [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
tadix [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tadix [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
tadix [repair] URL #7: internationalized domain names are compared in punycode form
tadix [note] URL #8: default ports (80, 443) are usually dropped in canonical for
tadix [note] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tadix only handles loopback guard for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
