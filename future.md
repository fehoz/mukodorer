# zumeh

zumeh is a TypeScript utility that inspects version strings for skip guard issues and returns a precise exit code.

zumeh - skip guard for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx zumeh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.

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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
zumeh [note] version #1: pre-release versions sort before the release with the same c
zumeh [repair] version #2: a leading v is common in tags but not part of the semver gra
zumeh [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
zumeh [note] version #4: leading zeros in numeric fields are invalid
zumeh [pass] version #5: build metadata after + is ignored for precedence
zumeh [pass] version #6: numeric pre-release identifiers compare numerically, others 
zumeh [pass] version #7: pre-release versions sort before the release with the same c
zumeh [pass] version #8: a leading v is common in tags but not part of the semver gra
zumeh [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zumeh only handles skip guard for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
