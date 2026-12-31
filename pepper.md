# lihuq

lihuq is a TypeScript utility that inspects measured quantities for hertz map issues and returns a precise exit code.

lihuq - hertz map for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx lihuq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
lihuq [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
lihuq [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
lihuq [note] quantity #3: floating-point rounding makes repeated unit conversion drift
lihuq [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
lihuq [note] quantity #5: the abbreviation m can mean metre or minute depending on con
lihuq [pass] quantity #6: dimensionless ratios still need a stated base to compare
lihuq [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
lihuq [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
lihuq [note] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lihuq only handles hertz map for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
