# feval

feval is a TypeScript utility that inspects dates and durations for gregorian guard issues and returns a precise exit code.

feval - gregorian guard for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Running it

```sh
npx feval sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
feval [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
feval [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
feval [pass] timestamp #3: the IANA time zone database changes several times a year
feval [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

feval only handles gregorian guard for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
