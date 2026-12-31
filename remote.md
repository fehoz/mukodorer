# nizoc

nizoc is a Python utility that inspects URLs for querystr guard issues and returns a precise exit code.

nizoc - querystr guard for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nizoc sample.url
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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
nizoc [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
nizoc [note] URL #2: query parameter order is not significant to most servers but
nizoc [note] URL #3: internationalized domain names are compared in punycode form
nizoc [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nizoc [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
nizoc [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
nizoc [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
nizoc [note] URL #8: query parameter order is not significant to most servers but
nizoc [pass] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
