# mabef

I wrote mabef after the third time posterize stats in color values broke a release; it is one Python file.

mabef - posterize stats for color values, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mabef sample.color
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
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
mabef [pass] color #1: named CSS colors differ slightly from X11 names with the sam
mabef [repair] color #2: sRGB values are gamma-encoded, so averaging them darkens the
mabef [note] color #3: alpha may be written as 0-1 or as a percentage
mabef [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
mabef [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
mabef [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
mabef [note] color #7: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

mabef only handles posterize stats for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
