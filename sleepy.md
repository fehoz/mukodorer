# lanuf

I wrote lanuf after the third time rrggbb scan in color values broke a release; it is one Python file.

lanuf - rrggbb scan for color values, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lanuf sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
lanuf [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
lanuf [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
lanuf [note] color #3: named CSS colors differ slightly from X11 names with the sam
lanuf [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
lanuf [note] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
lanuf [note] color #6: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lanuf only handles rrggbb scan for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
