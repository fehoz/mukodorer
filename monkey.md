# suvor

suvor is a TypeScript utility that inspects measured quantities for pound fix issues and returns a precise exit code.

suvor - pound fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx suvor sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
suvor [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
suvor [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
suvor [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
suvor [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
suvor [note] quantity #5: US customary and imperial gallons differ by about 20 percent
suvor [note] quantity #6: dimensionless ratios still need a stated base to compare
suvor [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
suvor [pass] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
suvor [pass] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

suvor only handles pound fix for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
