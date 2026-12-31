# buqiz

buqiz is a TypeScript utility that inspects version strings for grammar summary issues and returns a precise exit code.

buqiz - grammar summary for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx buqiz sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, pre-release versions sort before the release with the same core version.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
buqiz [repair] version #1: build metadata after + is ignored for precedence
buqiz [repair] version #2: pre-release versions sort before the release with the same c
buqiz [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
buqiz [pass] version #4: leading zeros in numeric fields are invalid
buqiz [pass] version #5: a leading v is common in tags but not part of the semver gra
buqiz [note] version #6: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

buqiz only handles grammar summary for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
