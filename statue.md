# segeq

segeq is a TypeScript utility that inspects version strings for upper fix issues and returns a precise exit code.

segeq - upper fix for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/mukodorer/releases) and [wiki](https://github.com/fehoz/mukodorer/wiki)

## Getting it

```sh
npm install github:fehoz/mukodorer
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx segeq sample.semver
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
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: build metadata after + is ignored for precedence. Also, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
segeq [note] version #1: build metadata after + is ignored for precedence
segeq [repair] version #2: a leading v is common in tags but not part of the semver gra
segeq [repair] version #3: numeric pre-release identifiers compare numerically, others 
segeq [repair] version #4: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

segeq only handles upper fix for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
