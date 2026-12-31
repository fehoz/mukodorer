# welic

I wrote welic after the third time upper trace in version strings broke a release; it is one TypeScript file.

welic - upper trace for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx welic sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
welic [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
welic [note] version #2: numeric pre-release identifiers compare numerically, others 
welic [repair] version #3: a leading v is common in tags but not part of the semver gra
welic [pass] version #4: leading zeros in numeric fields are invalid
welic [repair] version #5: build metadata after + is ignored for precedence
welic [note] version #6: pre-release versions sort before the release with the same c
welic [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
welic [note] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

welic only handles upper trace for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

welic only handles upper trace for version strings. Anything else is left to other tools.
