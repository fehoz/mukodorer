# ruqag

ruqag is a TypeScript utility that inspects measured quantities for hectare report issues and returns a precise exit code.

ruqag - hectare report for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx ruqag sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
ruqag [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
ruqag [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
ruqag [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
ruqag [note] quantity #4: US customary and imperial gallons differ by about 20 percent
ruqag [repair] quantity #5: dimensionless ratios still need a stated base to compare
ruqag [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
ruqag [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

ruqag only handles hectare report for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
