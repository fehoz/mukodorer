# lenar

I wrote lenar after the third time swatch lint in color values broke a release; it is one Python file.

lenar - swatch lint for color values, in Python


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: alpha may be written as 0-1 or as a percentage, while hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m lenar sample.color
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
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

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
| `--limit N` | inspect at most N colors |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
lenar [repair] color #1: alpha may be written as 0-1 or as a percentage
lenar [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
lenar [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
lenar [note] color #4: named CSS colors differ slightly from X11 names with the sam
lenar [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
lenar [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
lenar [note] color #7: alpha may be written as 0-1 or as a percentage
lenar [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
lenar [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

lenar only handles swatch lint for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
