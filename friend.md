# qajin

qajin is a Python utility that inspects color values for dither audit issues and returns a precise exit code.

qajin - dither audit for color values, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: hex colors come in 3, 4, 6 and 8 digit forms, while named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m qajin sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/fehoz/mukodorer
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
qajin [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
qajin [repair] color #2: named CSS colors differ slightly from X11 names with the sam
qajin [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
qajin [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
qajin [note] color #5: alpha may be written as 0-1 or as a percentage
qajin [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
qajin [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qajin only handles dither audit for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
