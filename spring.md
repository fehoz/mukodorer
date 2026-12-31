# wiwuj

wiwuj is a Python utility that inspects URLs for homoglyph count issues and returns a precise exit code.

wiwuj - homoglyph count for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m wiwuj sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
wiwuj [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wiwuj [note] URL #2: query parameter order is not significant to most servers but
wiwuj [pass] URL #3: internationalized domain names are compared in punycode form
wiwuj [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
wiwuj [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
wiwuj [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
wiwuj [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wiwuj [repair] URL #8: query parameter order is not significant to most servers but
wiwuj [pass] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wiwuj only handles homoglyph count for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
