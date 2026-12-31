# wofam

wofam is a Python utility that inspects color values for multiply score issues and returns a precise exit code.

wofam - multiply score for color values, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Running it

```sh
python -m wofam sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
wofam [note] color #1: named CSS colors differ slightly from X11 names with the sam
wofam [repair] color #2: alpha may be written as 0-1 or as a percentage
wofam [repair] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
wofam [pass] color #4: hex colors come in 3, 4, 6 and 8 digit forms
wofam [pass] color #5: sRGB values are gamma-encoded, so averaging them darkens the
wofam [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
wofam [repair] color #7: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wofam only handles multiply score for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
