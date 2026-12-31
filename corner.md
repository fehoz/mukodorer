# perux

perux is a TypeScript utility that inspects measured quantities for lumen stats issues and returns a precise exit code.

perux - lumen stats for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx perux sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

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
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
perux [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
perux [note] quantity #2: floating-point rounding makes repeated unit conversion drift
perux [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
perux [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
perux [note] quantity #5: dimensionless ratios still need a stated base to compare
perux [note] quantity #6: US customary and imperial gallons differ by about 20 percent
perux [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
perux [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
perux [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
