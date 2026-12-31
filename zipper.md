# ruwer

ruwer is a Python utility that inspects URLs for iri count issues and returns a precise exit code.

ruwer - iri count for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m ruwer sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
ruwer [repair] URL #1: internationalized domain names are compared in punycode form
ruwer [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
ruwer [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
ruwer [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
ruwer [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
ruwer [pass] URL #6: query parameter order is not significant to most servers but
ruwer [pass] URL #7: internationalized domain names are compared in punycode form
ruwer [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
ruwer [pass] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ruwer only handles iri count for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
