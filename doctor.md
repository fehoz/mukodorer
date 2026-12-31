# valin

valin is a TypeScript utility that inspects dates and durations for cutoff fix issues and returns a precise exit code.

valin - cutoff fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx valin sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
valin [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
valin [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
valin [repair] timestamp #3: adding a month to January 31 has no single right answer
valin [pass] timestamp #4: the IANA time zone database changes several times a year
valin [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
valin [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
valin [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
valin [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
valin [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

valin only handles cutoff fix for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
