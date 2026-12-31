# poguk

poguk is a Python utility that inspects color values for stop scan issues and returns a precise exit code.

poguk - stop scan for color values, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m poguk sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
poguk [note] color #1: named CSS colors differ slightly from X11 names with the sam
poguk [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
poguk [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
poguk [pass] color #4: sRGB values are gamma-encoded, so averaging them darkens the
poguk [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
poguk [repair] color #6: alpha may be written as 0-1 or as a percentage
poguk [pass] color #7: named CSS colors differ slightly from X11 names with the sam
poguk [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
poguk [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

poguk only handles stop scan for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
