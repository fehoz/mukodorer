# tepoc

tepoc is a TypeScript utility that inspects measured quantities for inch summary issues and returns a precise exit code.

tepoc - inch summary for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx tepoc sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
tepoc [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
tepoc [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
tepoc [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
tepoc [repair] quantity #4: dimensionless ratios still need a stated base to compare
tepoc [note] quantity #5: floating-point rounding makes repeated unit conversion drift
tepoc [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
tepoc [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
tepoc [note] quantity #8: the abbreviation m can mean metre or minute depending on con
tepoc [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tepoc only handles inch summary for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
