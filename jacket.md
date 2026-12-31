# cuhiv

cuhiv is a Python utility that inspects color values for posterize score issues and returns a precise exit code.

cuhiv - posterize score for color values, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m cuhiv sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
cuhiv [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
cuhiv [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
cuhiv [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
cuhiv [pass] color #4: named CSS colors differ slightly from X11 names with the sam
cuhiv [note] color #5: alpha may be written as 0-1 or as a percentage
cuhiv [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
cuhiv [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
cuhiv [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
cuhiv [repair] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

cuhiv only handles posterize score for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
