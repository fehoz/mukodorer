# hogud

hogud is a TypeScript utility that inspects dates and durations for timer diff issues and returns a precise exit code.

hogud - timer diff for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx hogud sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
hogud [note] timestamp #1: adding a month to January 31 has no single right answer
hogud [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
hogud [repair] timestamp #3: the IANA time zone database changes several times a year
hogud [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
hogud [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
hogud [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
hogud [note] timestamp #7: adding a month to January 31 has no single right answer
hogud [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hogud only handles timer diff for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
