# pifup

pifup is a Python utility that inspects URLs for protorel summary issues and returns a precise exit code.

pifup - protorel summary for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pifup sample.url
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
pifup [note] URL #1: default ports (80, 443) are usually dropped in canonical for
pifup [pass] URL #2: query parameter order is not significant to most servers but
pifup [repair] URL #3: internationalized domain names are compared in punycode form
pifup [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
pifup [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
pifup [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
pifup [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
pifup [repair] URL #8: query parameter order is not significant to most servers but
pifup [note] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pifup only handles protorel summary for URLs. Anything else is left to other tools.
