# xizov

xizov is a TypeScript utility that inspects measured quantities for ampere map issues and returns a precise exit code.

xizov - ampere map for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xizov sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
xizov [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
xizov [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
xizov [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
xizov [note] quantity #4: dimensionless ratios still need a stated base to compare
xizov [note] quantity #5: US customary and imperial gallons differ by about 20 percent
xizov [note] quantity #6: floating-point rounding makes repeated unit conversion drift
xizov [note] quantity #7: the abbreviation m can mean metre or minute depending on con
xizov [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
xizov [pass] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
